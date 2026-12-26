# Logistics Cohort Cost Attribution Through 2 Region Percentage Feature Flag Rollouts

For a staged SaaS feature flag rollout, choose tenant-stable percentage assignment, persist each operation's decision before dispatching work, and compare cost only within reconciled cohort windows. TL;DR: for a logistics experiment spanning EU and US tenants, the flag controls exposure; an attribution ledger establishes which treatment incurred each cost. Increase exposure only after that ledger reconciles with completed work and recorded resource consumption.

This decision addresses a measurement problem: a delivery-planning change can appear cheaper when its retries, delayed writes, or unfinished operations are missing from the comparison. OpenTelemetry describes metrics as aggregations of measurements over a period of time. That makes metrics useful for watching a rollout, but an aggregate alone cannot establish which logical shipment-planning operation incurred a particular storage charge. The proposed design therefore keeps operation-level attribution records alongside bounded aggregate telemetry.

## How should a SaaS feature flag percentage rollout preserve cohort accounting?

The decision unit is a tenant. The accounting unit is a logical planning operation. Users within that tenant share an eligibility decision, even when they submit different amounts of work. Mixing them produces an attractive dashboard with an unclear denominator, especially when one large logistics tenant submits far more work than several smaller tenants combined. A percentage of tenants is not a promise about the percentage of requests, bytes, or cost.

Define the comparison before enabling the flag: tenants enrolled in each region, treatment and control assignments, a fixed observation window, and the workload categories that qualify for comparison. For example, a proposed experiment could compare route-plan generation within each enrollment region and shipment-count band. These are design choices, not observations from a running fleet. Their purpose is to keep a change in workload composition from masquerading as a treatment effect.

Count finished work.

For cost attribution, retain both resource cost per completed logical operation and total experiment resource cost. The first needs an explicit completion definition; the second must include failed work and pending work. A lower completion rate can otherwise make a per-completion figure look better merely because the omitted work never reached the accounting stage. Keep completion rate and pending age next to the comparison, and suspend interpretation when those populations no longer reconcile.

The architecture decision is to use stable assignment plus a durable attribution ledger, with metrics serving as the operational view. Its acceptance criterion is measurement validity: can the team explain every counted completion and every attributed resource event under the same experiment revision? Decimal precision can't fix an ambiguous population.

## Decision boundaries before storage writes

Several invariants define the proposal. An operation receives one experiment revision and one treatment decision before its first external side effect. Retries reuse that decision. A later ramp changes eligibility for new operations; it does not rewrite the treatment of work already dispatched. Cohort membership records the enrollment region, while execution region is a separate field, so a regional handoff does not silently move historical costs between populations.

Stable does not mean durable.

A hash calculation can be repeated, but it cannot prove which policy revision a worker actually used. Store the decision with the logical operation under a uniqueness constraint, and release work only after that record is durable under the storage system's documented acknowledgment contract. If a transactional outbox is available, make the decision and dispatch intent part of that transaction. Otherwise, specify a recovery protocol for the gap between committing the decision and sending the work; an ambiguous dispatch must be reconciled before another worker creates a second logical operation.

The failure boundary matters more than the happy path. A worker that cannot read an existing decision should defer that operation and expose the failure, because independently evaluating a new policy during a retry can split one operation across treatments. A release halt stops admission to treatment for new work. It cannot erase resource consumption already incurred or undo a write; compatibility and compensation for existing writes need their own deployment plan.

Define resource events separately from transport deliveries. Repeated delivery of the same event must not add cost twice, while a real second storage attempt must remain a distinct event with attributable resource consumption. Deduplicate by the producer's durable event identifier, preserve attempt identity, and reject conflicting payloads under one identifier. Silently choosing whichever copy arrives last would turn storage delivery order into an accounting rule.

Consider a hypothetical planning operation enrolled in the EU treatment cohort: its first storage attempt consumes resources, its acknowledgment is lost, and a retry completes after the execution has moved to the US. The ledger should retain the EU enrollment cohort, record the actual execution region for each attempt, attach both resource events to the original treatment decision, and count the logical completion once. If delivery repeats the first resource event, its event identifier prevents double counting; if the retry really consumes resources, its distinct attempt event remains chargeable. Now suppose the policy threshold changed between those attempts. Re-evaluating eligibility would permit the accounting pipeline to charge part of one operation to control, even though the operation started under treatment, so the retry must retrieve the committed decision. A missing first resource event is a reconciliation gap, not permission to declare the operation cheaper. An unmatched second event is also a gap, even if the completion counter looks correct. This is the price of preserving an explainable comparison: the design accepts delayed publication and extra retained evidence because a quick total that discards ambiguous attempts cannot answer the experiment's cost question.

## Options and their measurement limits

The relevant trade-off is how much evidence survives retries and asynchronous completion. This table compares proposed accounting designs rather than product capabilities.

| Option | Attribution evidence | Failure mode | Appropriate boundary |
| --- | --- | --- | --- |
| Fresh request sampling plus aggregate metrics | Counters for whichever branch each request took | A retry can cross treatments and detach cost from the original operation | Disposable request-level smoke checks without cohort cost claims |
| Stable tenant assignment plus aggregate metrics | Repeatable eligibility and regional aggregates | Late events and unfinished operations remain hard to reconcile individually | Early exposure monitoring with an explicitly provisional cost view |
| Persisted operation decisions plus resource ledger | Recorded treatment, logical completion, and deduplicated resource events | More retention, reconciliation, and correction work | Comparisons used to approve a logistics experiment ramp |

The selected option costs engineering effort and storage. That burden is justified when experiment results authorize a broader release, because the team can revisit a closed comparison after delayed consumption records arrive. Keep an accounting revision and publish corrections explicitly; overwriting yesterday's total without an explanation leaves reviewers unable to distinguish a new treatment effect from an ingestion repair.

## Critical path for stable percentage assignment

The following Python reference evaluator specifies an illustrative assignment contract for a backend implementation, including one written in Node.js. It prepares a decision; it neither persists it nor dispatches work. The production caller must first look up the logical operation, reuse its stored decision if present, and otherwise commit this candidate through the uniqueness boundary described above.

```python
from hashlib import sha256
import json


def candidate_decision(
    *, tenant_id, operation_id, enrollment_region,
    experiment_id, assignment_version, policy_revision,
    basis_points,
):
    if enrollment_region not in {"EU", "US"}:
        raise ValueError("An explicit enrollment region is required")
    if type(basis_points) is not int or not 0 <= basis_points <= 10000:
        raise ValueError("Use integer basis points from 0 to 10000")
    identifiers = (
        tenant_id, operation_id, experiment_id,
        assignment_version, policy_revision,
    )
    if any(not isinstance(value, str) or not value for value in identifiers):
        raise ValueError("Identifiers must be nonempty strings")

    # Assignment excludes the operation, region, and ramp revision.
    assignment_key = json.dumps(
        [experiment_id, assignment_version, tenant_id],
        ensure_ascii=True, separators=(",", ":"),
    ).encode("ascii")
    bucket = int.from_bytes(sha256(assignment_key).digest(), "big") % 10000
    return {
        "tenant_id": tenant_id,
        "operation_id": operation_id,
        "enrollment_region": enrollment_region,
        "experiment_id": experiment_id,
        "assignment_version": assignment_version,
        "policy_revision": policy_revision,
        "basis_points": basis_points,
        "bucket": bucket,
        "treatment": bucket < basis_points,
    }


# Illustrative policy input: 1,000 basis points means a 10% threshold.
candidate = candidate_decision(
    tenant_id="tenant-logistics-example",
    operation_id="planning-operation-example",
    enrollment_region="EU",
    experiment_id="route-planning-experiment",
    assignment_version="assignment-v1",
    policy_revision="ramp-1",
    basis_points=1000,
)
```

The percentage describes a threshold over 10,000 buckets. It does not guarantee that exactly 10% of a finite tenant population will be selected, and it says even less about the resulting share of storage traffic. Holding the assignment version constant preserves bucket positions when the threshold increases. Changing it constitutes a new assignment scheme and needs a separate comparison.

Cross-language equality is an acceptance test, not an assumption. For the Node.js implementation, publish test vectors covering identifier serialization, escaped characters, digest interpretation, and threshold boundaries; use integer arithmetic that preserves the full digest before taking the remainder. In particular, do not convert the digest to a floating-point number. The evaluator also treats identifiers as exact strings: any normalization belongs in the agreed identity contract.

Before deployment, test thresholds of 0 and 10,000, repeated evaluation, concurrent inserts for one operation, and a policy revision arriving between dispatch and retry. Then inject duplicate resource events, conflicting duplicates, a delayed completion, and a worker restart after committing its decision. Each test should establish an accounting invariant rather than merely checking that a boolean was returned.

## Reconciliation and the rejected shortcut

The proposed ledger joins a decision record, an operation outcome, and resource events. Record execution region and resource category with each event; retain event time and receipt time so the reconciliation process can distinguish late arrival from newly incurred work. Where a shared storage bill has no operation-level breakdown, declare an allocation rule and show the unallocated remainder. A modeled allocation should not be presented as directly measured tenant consumption.

Use bounded metric dimensions for experiment revision, treatment, enrollment region, and outcome. Keep operation identifiers in the attribution records rather than multiplying metric series by operation. OpenTelemetry's metrics concepts provide the aggregation vocabulary; the storage acknowledgment contract, deduplication rule, and reconciliation process must still be specified by this application. Those are separate responsibilities.

An illustrative closure policy might wait 24 hours after a window ends before publishing its first comparison. That is a proposed delay, not evidence that all events arrive within 24 hours. Choose the actual delay from measured arrival behavior, track missing outcomes and unmatched resource events, and reopen the accounting revision if later evidence changes the result. Until that evidence exists, report the window as provisional.

Reject fresh request sampling for the cohort cost decision. It remains useful for a disposable smoke check whose purpose is to observe immediate request behavior and whose results make no claim about tenant-level experiment economics.

Approve the next percentage stage only when EU and US comparisons each have a declared population, consistent treatment records, visible unfinished work, and a reconciled resource total. If one region fails those checks, preserve the evidence and defer its ramp. The useful result is an explainable attribution decision, including the cases where the data cannot yet support one.

## References

- OpenTelemetry, Metrics concepts: https://opentelemetry.io/docs/concepts/signals/metrics/
