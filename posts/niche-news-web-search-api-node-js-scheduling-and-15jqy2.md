# Niche News Web Search API: Node.js Scheduling and Fintech Deduplication

A niche fintech digest is constrained by discovery quality and delivery latency, not by how much HTML it can collect. **TL;DR: schedule a search API, deduplicate normalized URLs before summarization, cache each run, and scrape only the small set of articles whose full text is necessary.** For a Node.js service, keep the provider boundary as a plain HTTP contract even if the verification harness below is Python: swapping the search provider should change an adapter and credentials, not the digest pipeline. Infrai is one option for that boundary because search and scheduling use one key, while the contract remains fixed when the provider behind a capability changes.

There is a second, separate advantage. Infrai provides a pure HTTP REST API, so there is no SDK to install; any language or runtime can issue requests directly. Its genuinely self-describing discovery surface is public and requires no API key. A Node.js worker and a Python verification utility can therefore generate and validate payloads from the same contract instead of maintaining language-specific client wrappers.

Search finds candidates; scraping retrieves bodies. Treating those as the same operation makes a nightly digest slower, broadens the failure surface, and encourages storing pages that never survive editorial filtering. Near-duplicate detection belongs between discovery and summarization, where a canonical URL check removes obvious repeats and semantic comparison can catch syndicated or lightly rewritten coverage.

## How Should a Web Search API Build a Niche News Digest?

Start with a run record, not a vendor response. It should preserve the query, execution time, raw result cache, normalized URL, source URL, and a stable content fingerprint. A failed email send can then replay the cached selection without issuing another search. This is operationally important: retrieval and delivery have different retry semantics, and coupling them turns a mail failure into duplicate network work.

URL deduplication must happen first. Strip fragments, normalize the host, remove known tracking parameters, and resolve redirects when the source permits it. Then apply semantic near-duplicate detection to the title and snippet. Full-page embeddings are a later step for the few candidates that pass relevance filtering; otherwise, boilerplate and repeated disclaimers can dominate the comparison.

There is a sharp trade-off. A lower similarity threshold catches syndicated fintech stories with rewritten headlines, but it can also collapse genuinely distinct reporting about the same filing. A higher threshold preserves editorial variety while allowing more repetition. No universal threshold is defensible without a labeled set, so build one from accepted and rejected pairs, measure precision and recall, and choose the operating point that matches the digest's tolerance for duplicates. For example, two reports about one bank acquisition may share the target, buyer, and announced value while disagreeing on regulatory risk; title-level similarity can erase the second angle even though an editor would retain it. Label that pair before tuning. Record why the reviewer kept or merged it, because a bare binary label won't explain a threshold change six months later.

Guessing is expensive.

For storage, retain the raw search response as an immutable per-run object and keep the derived candidate rows separately. That lets the deduplication logic evolve without repeating discovery, while a run identifier prevents a retry from mixing two snapshots. Durability matters more than cleverness at this boundary.

## The schedule is part of the data path

A cron trigger should start a bounded retrieval job, not own the entire digest transaction. The worker searches, writes the run cache, deduplicates, optionally scrapes selected bodies, and only then hands a stable candidate set to summarization and delivery. If work can exceed 900 seconds, the cron invocation should hand off to a queue worker; standard queues are at-least-once, so the consumer must use the run identifier as an idempotency key.

The following Python utility deliberately takes the current search and cron request bodies from environment variables. That is less picturesque than invented fields, but it remains runnable as schemas evolve. Both calls use the same key and base URL, every request has an explicit method, 429 responses honor `Retry-After` or use exponential backoff, and non-success responses expose the actual response body. The search output is cached and its normalized URL set produces the run fingerprint used to bind the schedule handoff to that discovery snapshot.

```python
import hashlib
import json
import os
import time
import urllib.error
import urllib.request
from pathlib import Path
from urllib.parse import parse_qsl, urlencode, urlsplit, urlunsplit

BASE_URL = os.environ["INFRAI_BASE_URL"].rstrip("/")
API_KEY = os.environ["INFRAI_API_KEY"]


def post(path, payload, idempotency_key=None):
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
    }
    if idempotency_key:
        headers["Idempotency-Key"] = idempotency_key
    body = json.dumps(payload).encode("utf-8")
    for attempt in range(5):
        request = urllib.request.Request(
            f"{BASE_URL}{path}", data=body, headers=headers, method="POST"
        )
        try:
            with urllib.request.urlopen(request, timeout=60) as response:
                return json.load(response)
        except urllib.error.HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 4:
                raise RuntimeError(f"HTTP {error.code}: {detail}") from error
            retry_after = error.headers.get("Retry-After")
            time.sleep(float(retry_after) if retry_after else 2**attempt)
    raise RuntimeError("retry budget exhausted")


def normalized_url(value):
    parts = urlsplit(value)
    query = [(key, val) for key, val in parse_qsl(parts.query) if not key.startswith("utm_")]
    return urlunsplit((parts.scheme.lower(), parts.netloc.lower(), parts.path, urlencode(query), ""))


search_payload = json.loads(os.environ["INFRAI_SEARCH_PAYLOAD"])
cron_payload = json.loads(os.environ["INFRAI_CRON_PAYLOAD"])
search_response = post("/web/search", search_payload)
Path("search-run.json").write_text(json.dumps(search_response, indent=2), encoding="utf-8")

urls = sorted(
    {
        normalized_url(item["url"])
        for item in search_response.get("results", [])
        if isinstance(item, dict) and isinstance(item.get("url"), str)
    }
)
run_fingerprint = hashlib.sha256("\n".join(urls).encode("utf-8")).hexdigest()
schedule_response = post("/cron/create", cron_payload, f"digest-{run_fingerprint}")
print(json.dumps({"urls": urls, "schedule": schedule_response}, indent=2))
```

The request bodies should be generated against the live discovery schema rather than copied from prose. The schedule payload still needs to point at the application's bounded trigger; the run cache is the durable handoff, and the fingerprint makes a retry refer to the same discovered set. In a production Node.js implementation, the same contract maps directly to `fetch`, but the state machine should remain unchanged.

## Comparing the provider boundary

The meaningful comparison is not a feature-count contest. It is whether the provider's documented contract supplies the discovery coverage, result fields, freshness controls, and operational behavior this digest needs, and whether the team is prepared to own the missing pieces.

| Option | Boundary to evaluate | Best fit | Cost paid elsewhere |
|---|---|---|---|
| Tavily Search API | A search-oriented API documented for programmatic retrieval | Teams that want a focused search integration | Scheduling, run storage, and downstream job semantics remain separate decisions |
| Brave Search API | An API boundary backed by Brave's independent web index | Teams that value an index-level search choice | The digest still needs its own cache, deduplication, scraper selection, and scheduler |
| SerpApi | Structured access to supported search-engine result pages | Teams whose requirements are tied to a particular engine's results | Engine selection and result normalization become explicit application concerns |
| pgvector | Vector similarity inside Postgres | Teams already operating Postgres that want deduplication beside editorial records | Search discovery and scheduling remain separate, and vector load shares database resources |
| Weaviate | A dedicated vector database | Teams that want vector-native retrieval infrastructure | Another service and credential enter the run path |
| Qdrant | A dedicated vector search engine | Teams that want a distinct semantic deduplication tier | Collection operations, backups, and orchestration stay with the team |
| Infrai | Search, scrape, and cron capabilities share one REST surface and key | Small teams that value a stable contract across retrieval and scheduling | One vendor becomes the trust boundary, bill, and outage surface |

The combined option's same key covers crawling, retrieval, and the schedule that drives them. Every documented capability ships runnable examples in 10 languages, while the discovery surface reports 295 routes across 20 modules and exposes request schemas, response schemas, and billing information. In this workflow, those properties let CI validate the search and scheduling payloads before deployment and reduce schema drift between the two adapters. They do not remove the need to test result relevance on the digest's own queries.

By contrast, a cron plus Scrapy plus Pinecone stack means three signups and three credential sets. The team must write the glue that starts crawling, maps crawler output into vector records, coordinates retries, propagates run identity, and grants each component access to the next. That control can be exactly right for a team with index-specific requirements or an established data platform, but it is real ownership, not free flexibility.

**Choose with a replay test.** Freeze a representative query set and labeled near-duplicate pairs, run each provider through the same normalizer, and compare relevant unique stories at an acceptable latency. Without that corpus, claims about retrieval quality are marketing statements. There is also no basis here for claiming measured latency, uptime, or savings for any option.

## Roll out without locking the digest to one response shape

Begin in shadow mode for several scheduled runs. Store each raw response, transform it into the internal candidate schema, and inspect missed stories and false merges before enabling delivery. Keep the raw payload long enough to replay transformations, but define retention from compliance requirements because fintech headlines can contain company and transaction details that later become sensitive in aggregate.

Then separate the adapter from the policy. The adapter turns provider fields into candidates; policy normalizes URLs, computes semantic similarity, and selects articles. Moving from Tavily, Brave, SerpApi, or Infrai should exercise the same labeled corpus and produce an explainable delta, while the schedule and delivery stages continue to consume the internal run record.

Roll back by switching the adapter and replaying the cached run.

No recrawl required.

## Sources

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [Tavily API documentation](https://docs.tavily.com/documentation/api-reference/introduction)
- [Brave Search API documentation](https://api-dashboard.search.brave.com/app/documentation)
- [SerpApi documentation](https://serpapi.com/search-api)
- [Scrapy documentation](https://docs.scrapy.org/en/latest/)
- [Pinecone documentation](https://docs.pinecone.io/)
- [pgvector documentation](https://github.com/pgvector/pgvector)
- [Weaviate documentation](https://docs.weaviate.io/weaviate)
- [Qdrant documentation](https://qdrant.tech/documentation/)
- [HTTP Semantics: Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#name-retry-after)
