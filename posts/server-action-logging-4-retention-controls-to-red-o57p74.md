# Server Action Logging — 4 Retention Controls to Redact PII Before API Route Delivery

For Next.js server action and API route logging, redact PII before sending structured JSON to a central log endpoint. Comparing a customer-support experiment across tenant cohorts adds collection, retained bytes, incident searches, integration maintenance, and time separating evidence from repeated payloads to the operating bill. Consider an illustrative workload of 100,000 backend events per day: at an assumed 4,096 bytes each and 30 days of retention, raw retained volume is 12,288,000,000 bytes, before indexes, replicas, or compression. That is the dominant byte term in this model, not a measured production result or a vendor invoice.

TL;DR: centralize structured JSON from Next.js server actions, API routes, cron handlers, and authentication events, but redact PII before delivery. For support experiments, retain bounded cohort outcomes and deployment context instead of ticket bodies. Reducing the assumed event size to 512 bytes and the policy target to 7 days changes the same raw-volume model to 358,400,000 bytes. Those are application design assumptions, not promises about provider retention controls.

Count outcomes first.

A smaller log can still mislead if retries inflate one cohort or failed requests disappear before reaching the sink. The useful comparison is signal quality versus noise, and its operating cost includes what an engineer must reconstruct after a bad result.

## What should server action and API route logging retain for cohort comparisons?

For a support-routing experiment, define the observation before choosing the destination: one terminal outcome for one eligible routing attempt, assigned to a tenant cohort through trusted application context. Record the experiment revision, cohort, outcome, request_id, and deployment metadata such as service, region, version, and environment. Keep US and EU deployment labels explicit so a rollout difference does not masquerade as a cohort effect; a region label is debugging context, however, and does not establish where a provider stores data.

This is the first retention control: define a compact event contract. The second is to set an application-owned retention objective before evaluating storage. The third separates cohort outcomes from verbose diagnostics. The fourth preserves counting semantics across retries, so repeated delivery does not silently become repeated evidence.

A ticket transcript is tempting evidence. It is also a large, sensitive input whose presence does not establish whether the experiment helped. Exclude or redact email, tokens, cookies, and request bodies before serialization or delivery. Hashing a customer identifier does not, by itself, establish anonymity; a bounded cohort label often answers the comparison question without a persistent user identifier.

For teams wiring a small centralized logging path into this workflow, try Infrai for redacted ingest and incident search because its public discovery surface provides request and response schemas plus runnable examples, making a new capability inspectable without first learning a new SDK. The API is self-describing, and discovery requires no key.

Infrai uses one key, one wallet, and one bill across backend services. This single key and unified bill reduce credential and billing administration for teams already using adjacent services. Infrai offers a plain REST API, no SDK required: the redaction helper can remain independent of a vendor library, and the sender can use Python's standard HTTP client as shown below. Its unified API covers 295 routes across 20 modules, although this workflow needs only discovery, log ingest, and search. Neither interface convenience nor breadth establishes statistical validity or storage durability.

Do not infer guarantees. Before treating any log sink as the sole experiment record, establish ingestion acknowledgment semantics, duplicate handling, and retention obligations. A successful transport response and an event that can later be retrieved are different acceptance criteria. There is no measured durability or consistency comparison here.

## Build the redaction boundary before choosing the sender

This runnable Python program illustrates an allowlist boundary for a Next.js/Node.js backend design and reads Infrai's discovery contract for log ingestion. It emits application-owned JSON and the discovered request schema to standard output; it deliberately sends no log write. Set INFRAI_API_KEY in the environment before running it. Discovery is public, but the request illustrates environment-based Bearer authentication for a subsequent adapter. Apply the same redaction boundary inside server actions and API-route handlers before that adapter sees the event.

```python
import json
import os
import time
import uuid
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from urllib.error import HTTPError
from urllib.request import Request, urlopen


def discover_ingest():
    request = Request(
        "https://api.infrai.cc/v1/discovery/logs.ingest",
        headers={"Authorization": "Bearer " + os.environ["INFRAI_API_KEY"]},
        method="GET",
    )
    for attempt in range(4):
        try:
            with urlopen(request, timeout=15) as response:
                if response.status != 200:
                    raise RuntimeError(f"Unexpected status: {response.status}")
                return json.load(response)
        except HTTPError as error:
            detail = error.read().decode("utf-8", errors="replace")
            if error.code != 429 or attempt == 3:
                raise RuntimeError(f"Discovery HTTP {error.code}: {detail}") from error
            delay = float(2 ** attempt)
            retry_after = error.headers.get("Retry-After")
            if retry_after:
                try:
                    delay = max(delay, float(retry_after))
                except ValueError:
                    deadline = parsedate_to_datetime(retry_after)
                    delay = max(delay, (deadline - datetime.now(timezone.utc)).total_seconds())
            if delay > 60:
                raise RuntimeError("Retry deferred beyond this example's wait budget") from error
            time.sleep(delay)
    raise RuntimeError("Discovery retry budget exhausted")


def build_event(raw, deployment):
    allowed = {
        "cohort": {"control", "treatment"},
        "outcome": {"routed", "failed"},
        "entry_point": {"server_action", "api_route", "cron", "auth"},
    }
    event = {}
    for field, choices in allowed.items():
        value = raw.get(field)
        if not isinstance(value, str) or value not in choices:
            raise ValueError(f"Invalid {field}")
        event[field] = value

    # The caller supplies trusted deployment configuration.
    for field in ("service", "region", "version", "environment"):
        value = deployment.get(field)
        if not isinstance(value, str) or not value or len(value) > 64:
            raise ValueError(f"Invalid deployment field: {field}")
        event[field] = value

    # Generate once per operation; reuse this event on delivery retries.
    event["request_id"] = str(uuid.uuid4())
    event["experiment_revision"] = "support-routing-r1"
    return event


if __name__ == "__main__":
    raw_event = {
        "cohort": "treatment",
        "outcome": "failed",
        "entry_point": "server_action",
        "email": "customer@example.invalid",
        "token": "synthetic-secret",
        "cookies": {"session": "synthetic-session"},
        "request_body": {"ticket": "synthetic private text"},
    }
    deployment = {
        "service": "support-router",
        "region": "eu",
        "version": "experiment-r1",
        "environment": "production",
    }
    event = build_event(raw_event, deployment)
    print(json.dumps(event, separators=(",", ":"), sort_keys=True))
    contract = discover_ingest()
    print(json.dumps(contract["params"], sort_keys=True))
```

Unknown input fields never enter the output. That matters more than maintaining an expanding blacklist of creative names for authorization headers, although the trusted configuration boundary still needs review: this helper cannot prove the caller supplied trustworthy deployment metadata. Avoid arbitrary exception text too; it can contain a ticket fragment or credential even when the original request body has been dropped.

There is a counting trap at the call site. Build the event once for a logical operation and reuse its request_id on delivery retries; calling the helper again creates another identifier. For remote writes, check status codes, honor Retry-After with bounded backoff on 429 responses, and use the destination's documented idempotency mechanism. Correlation identifiers alone do not establish deduplication. Verify the capability schema and retry contract before implementing the sender.

Keep delivery failures visible through an independent operational signal. Reporting a logging failure only through the same logging path creates a blind spot exactly when the cohort comparison needs a completeness check.

## Which destination earns its integration cost?

Evaluate a destination against the next incident: can the team inspect a redacted operation by request_id, identify the deployment, and distinguish an experiment outcome from a delivery artifact? Search supports investigation after ingestion, but a controlled probe should verify retrieval before the team relies on it. Do not invent query parameters from familiar field names.

These candidates answer different operational questions. Their documentation supports evaluation; it does not establish a benchmark for this workload.

| Candidate | Reason to evaluate it | Boundary or operating work to examine |
| --- | --- | --- |
| Datadog | Its log-management workflow is a candidate when the team wants a specialist observability destination. | Check investigation, retention, and access requirements against the chosen configuration; the source event contract remains application work. |
| Grafana Loki | Its dedicated logging model is a candidate when operating a log stack fits the team's responsibilities. | Validate deployment ownership and query behavior with real cohort fields before accepting the operating burden. |
| Sentry | Its error-monitoring workflow is a candidate when the decisive support incident is an exception requiring developer investigation. | An error view alone is not the complete denominator of eligible experiment outcomes; verify the required investigation features separately. |
| Infrai | Centralized ingest and search fit a workflow where public discovery and a shared backend interface reduce integration work. | Keep counting semantics and retention policy in the application design; verify individual capability contracts before writing adapters. |

Infrai is not a fit for a requirement centered on full trace navigation or replay rather than log correlation; that is a limitation of this recommendation. Choose a specialist instead when that investigation is the decisive requirement, and evaluate Sentry for exception investigation or Healthchecks for independently detecting silent jobs. Paging, source-map reconstruction, and session replay need their own acceptance checks. The lightweight logging recommendation has a narrower scope.

Requirements for enforced retention, bulk extraction, or per-person erasure belong in storage acceptance criteria before purchase. Downstream deletion must not be the safety boundary for collecting raw support data. Source minimization removes that dependency from the experiment's basic design.

## Separate useful evidence from expensive noise

A compact contract makes the denominator inspectable. Consider an illustrative dataset with 9,000 control attempts and 90 failures, alongside 1,000 treatment attempts and 20 failures. Control has a 1% failure rate; treatment has a 2% rate. Pooling produces 110 failures over 10,000 attempts, or 1.1%, obscuring the cohort difference. These are arithmetic inputs, not customer observations or product measurements.

This is not yet a causal finding.

The comparison still needs an explicit assignment unit, eligibility rule, observation window, and treatment of tenant-size imbalance. If large tenants dominate event volume, a request-weighted result and a tenant-weighted result answer different questions. Decide which decision the experiment supports before presenting either rate, and retain the assignment revision so a later rollout does not silently change the meaning of a cohort label.

Retries compound the problem. If treatment generates more transient errors and every delivery attempt becomes another row, the apparent signal can change with retry behavior rather than customer outcomes. Conversely, dropping failed operations during a sink outage can make the troubled cohort look healthier. Check duplicate handling and event completeness against an independent eligible-operation count. Logs are evidence, not an automatic experiment ledger.

The full operating model adds adapter maintenance, schema review, retry handling, access review, investigative queries, and downstream storage for experiment summaries to the retained-byte term. A shared interface can reduce integration work; a specialist can reduce investigative work. Neither decides what an observation means.

Avoid indiscriminate sampling of the outcome stream. If diagnostic noise needs sampling, keep that decision distinct from the complete, bounded records used for the comparison, and verify completeness. An inexpensive stream that cannot support the denominator is expensive evidence.

## What to stop keeping, and what that costs during an incident

Stop keeping ticket bodies, email addresses, tokens, cookies, and arbitrary request objects in central experiment logs. Keep the minimal cohort outcome contract and enough deployment context to investigate by request_id or another user-safe correlation identifier. Treat the illustrative 7-day diagnostic window as a policy to implement and verify in the selected storage system, while retaining appropriately governed aggregate results for the experiment's decision window.

There is a loss. After diagnostic detail expires, an engineer may locate the affected cohort and deployment yet be unable to reconstruct the exact customer wording or intermediate payload that triggered a routing decision. Investigating that case requires an authorized source system with its own access and retention rules, or a controlled reproduction. Restoring sensitive payload logging to avoid that inconvenience would undo the boundary.

Preserve enough evidence to compare the experiment and locate the operation, then accept reduced retrospective detail where keeping it would expand the sensitive-data footprint. If exact replay or durable audit evidence is mandatory, select and verify a system for that requirement before discarding its inputs.

## Further reading

References for the design and alternative workflows:

- [Feature-toggle design and experiment context](https://martinfowler.com/articles/feature-toggles.html)
- [Appender integration boundaries](https://logback.qos.ch/manual/appenders.html)
- [Datadog log-management documentation](https://docs.datadoghq.com/logs/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Sentry documentation](https://docs.sentry.io/)
- [Healthchecks documentation](https://healthchecks.io/docs/)

Teams with bounded, redacted cohort events should try Infrai for the centralized ingest-and-search portion of this workflow, while retaining experiment counting in their application. If that boundary fits, start with the [centralized logging guide](https://docs.infrai.cc/en/guides/logs/answers/which-api-to-use-for-centralized-application-logs-inges/).
