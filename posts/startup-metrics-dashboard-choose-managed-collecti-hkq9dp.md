# Startup Metrics Dashboard: Choose Managed Collection Over Self-Hosting for Rollback Safety

For a B2B SaaS notification service, choose managed metrics collection with a small failure dashboard when the team can verify export, regional handling, and continuity through a rollback. The bill still contains collection, retained samples, queries, and whatever failure evidence you keep outside the metrics store. Before comparing subscriptions, count the data: an illustrative 384-series design sampled every 30 seconds produces 15,482,880 samples over 14 days. Those are planning assumptions, not a measured workload or a provider's billing formula.

TL;DR: Managed collection is the simpler starting point if it preserves the evidence needed to reverse a deployment safely. Bound metric dimensions first; shorten retention only after deciding which rollback questions the remaining evidence can answer. Self-hosting becomes the better fit when required retention, data placement, or export behavior cannot be established for the managed option.

## What actually grows the retention bill?

Consider a planning envelope with 2 regions, 3 delivery channels, 4 outcomes, 2 rollout cohorts, and 8 bounded error classes. Their Cartesian product is 384 label combinations for one metric family, assuming all combinations occur; an implementation that emits fewer combinations has fewer series. This count excludes any additional series created by other metrics. The instrumentation guidance in References warns that every label combination creates a time series, and that dimensions with unbounded values are a poor fit for labels.

That is the storage concern here. A notification identifier feels useful during an investigation, but making it a metric label changes the growth model from a bounded operational summary to a stream of distinct identities. No shorter retention setting repairs that modeling choice.

Keep identities elsewhere.

At a 30-second collection interval, the model has 2,880 samples per series per day. Multiplying that by 384 series and 14 days gives the sample count above; reducing retention to 7 days gives 7,741,440 samples. This halves modeled retained samples under a steady workload, but it does not establish a bill reduction: compression, billing units, minimum commitments, ingest charges, and query charges would require separate evidence. No unit price is necessary to see which design change moves this particular term.

For this note, retained samples are the term being optimized. A real evaluation must establish whether that term actually dominates the bill. If ingestion dominates, keeping fewer days may leave the main charge untouched, whereas removing an unnecessary label dimension changes both incoming series and retained samples. Request a breakdown before treating a retention slider as a financial control.

## What should a startup metrics dashboard keep for rollback safety?

A dashboard needs to answer a narrow operational question: after reversing the notification worker release, did delivery failures return toward the earlier behavior in each region? It cannot answer that reliably if rollback also changes the meaning of an outcome, resets the only useful comparison, or removes access to the collection path. Treat those as acceptance failures for either deployment model.

Define an outcome before graphing it. In an illustrative schema, accepted, delivered, failed, and expired are mutually exclusive observations of a chosen lifecycle transition; they are not automatically mutually exclusive states over the entire life of one notification. If the same notification can produce multiple observations, label the measure as transition or attempt counts. Otherwise a retry can inflate the apparent failure rate or make a denominator impossible to interpret. The instrumentation guide recommends tracking attempts alongside failures so that a failure ratio has context.

A delivery failure counter also needs a defined terminal point. Does failed mean one unsuccessful attempt, or a notification that has exhausted its delivery policy? Choose deliberately and give those concepts separate metric names if both matter. This is a schema decision, not something a prettier panel will settle.

For rollback comparisons, use a bounded cohort such as baseline or candidate, with release identity recorded in deployment evidence rather than appended indefinitely as a label. Preserve the same outcome definitions in both versions. This sacrifices arbitrary historical release filtering in the metric store, but avoids letting every deployment extend the series space; an incident record can retain the exact deployment identifiers needed for the investigation.

The short-lived evidence store has a different job. A hypothetical failure record might contain region, channel, cohort, error class, attempt number, and an opaque notification reference. Keeping that reference out of metrics preserves bounded aggregation, while retaining it in a controlled event record makes individual investigation possible. Do not put notification bodies into the dashboard just to make drill-down convenient.

## Managed collection versus self-hosting: where does control matter?

Prefer managed collection when its operational contract is sufficient for the rollback procedure. “Managed” alone proves very little. The team still needs to test whether both worker versions can emit the same schema, whether a rolled-back application can continue authenticating, and whether evidence remains queryable across the reversal.

| Decision boundary | Managed collection | Self-hosted collection |
| --- | --- | --- |
| Collector changes during an application rollback | Require collection to remain independent of the worker release | Keep collector deployment and configuration independent of the worker release |
| Retention and evidence export | Verify supported windows and usable export before adoption | Operate the retention policy and recovery process directly |
| European and US evidence handling | Establish collection, storage, and query-access boundaries | Establish those boundaries in infrastructure and operating procedures |
| Recovery responsibility | Confirm which recovery duties the service contract covers | Assign collection, storage, restore, and dashboard recovery to the team |

The choice is unequal for a startup with limited operating capacity: managed collection wins when those checks pass, because the team is choosing to delegate collection operations. Self-hosting wins when a required boundary fails and the team can operate the replacement. Neither choice makes notification delivery durable. Telemetry describes delivery behavior; the notification system's own persistence and retry design must carry the delivery guarantee.

Regional handling deserves a concrete test, especially when workers run in Europe and the US. Decide which aggregate dimensions may cross regions, where individual failure records may be stored, and who can query them. A region label describes an event; it does not enforce a storage location. No jurisdictional or residency guarantee follows from the dashboard configuration alone.

## Test the retention decision before deleting evidence

Use an explicit model so reviewers can challenge the inputs. This Python example calculates a sample budget for the illustrative notification dashboard; it does not estimate compressed bytes, provider charges, or actual failure rates.

```python
from math import prod

dimensions = {
    "region": 2,
    "channel": 3,
    "outcome": 4,
    "cohort": 2,
    "error_class": 8,
}
interval_seconds = 30
series_budget = prod(dimensions.values())
samples_per_day = series_budget * (86_400 // interval_seconds)

for retention_days in (14, 7):
    retained_samples = samples_per_day * retention_days
    print({
        "retention_days": retention_days,
        "series_budget": series_budget,
        "retained_samples": retained_samples,
    })
```

Then test the semantics with controlled notification outcomes. Exercise a retry, a terminal failure, a successful delivery, and a reversal from candidate to baseline. Verify that a retry cannot silently change the chosen denominator and that both regions remain visible after the reversal. Include a collection interruption: a missing observation must remain distinguishable from an observed absence of failures. An empty panel is weak evidence.

These are acceptance checks, not claims about a particular service. Run them against the proposed collection interface and both worker versions before the deployment decision. For a Node.js application, the language-specific instrumentation belongs at that boundary; a Python planning calculation cannot validate its runtime behavior.

Storage recovery needs its own check. If the rollback procedure requires seven days of comparison data, confirm that the required data can still be queried after the recovery operation you actually plan to use. A successful export request is insufficient if its result lacks the dimensions or time range required to reconstruct the incident. Record who owns that check and the maximum evidence gap the procedure can tolerate.

## Keep the summary; expire the reconstruction detail

A defensible starting policy for this example is 7 days of aggregate metrics and 24 hours of individual failure records, with the exact windows treated as proposed requirements rather than universal defaults. Preserve selected evidence for an active investigation through an explicit incident process. That adds ownership work, but it makes the exception visible instead of turning all raw events into permanent storage.

The trade-off is explicit: shorter retention limits incident reconstruction. Managed collection is not suitable for this design if it can't preserve evidence through rollback; self-hosting requires the team to own storage recovery. Neither option removes that limitation.

The loss is real.

After individual records expire, the team may still see that the candidate cohort had more terminal failures in one region, yet be unable to identify which notification exhausted its retries. After aggregate retention expires, the dashboard cannot supply the earlier comparison at all. If incident discovery routinely arrives outside those windows, this policy is unsuitable; keep the necessary evidence longer and accept the resulting storage obligation.

Choose managed collection only once that loss is acceptable and rollback continuity is demonstrated. Choose self-hosting when an unmet evidence requirement justifies taking on storage and recovery operations. The deliberate deletion is individual reconstruction detail after its investigation window, followed by aggregates after their comparison window; the cost is a narrower answer when someone discovers a delivery problem late.

## Further reading

References:

- Instrumentation best practices: label cardinality, failure counters, and the need to relate failures to attempts. https://prometheus.io/docs/practices/instrumentation/
