# Broad Audit Workflow

## Pass 1 — Independent strategy

Read product context, application boundaries, relevant requirements, operational safeguards and actual deployment/use. Do not start by defending current tests. Group by functional area. For each area identify qualifying unacceptable consequences or essential recurring correctness requirements, the smallest suitable protection, and ordinary recoverable risks to accept. Do not invent a numerical target.

## Pass 2 — Inventory and compare

Enumerate test modules and approximate test definitions and code volume, using consistent counting conventions. Note parameterized cases and shared fixture exclusions. Inspect tests against the independent strategy; distinguish complete inspection from sampling. Use history when accessible to identify maintenance hotspots without equating churn with false failures. Runtime measurements are optional only when already available or explicitly authorized; no execution is required.

For each test or materially equivalent group, record internally its identifiers, qualifying category (or neither), concrete defect, existing safeguards, marginal protection, decision, and rationale. Group only where the reasoning genuinely applies to all members. A sampled review cannot establish that every uninspected test is justified. Avoid mandatory per-test reports or permanent audit artifacts.

## Pass 3 — Recommendations and authorized cleanup

Prioritize clear deletions and meaningful maintenance savings. Specify actual candidate modules or checks, intended action, protection intentionally relinquished, surviving qualifying protection, and uncertainty. Estimate reductions only from inspected candidates; mark conceptual possibilities separately. Do not propose wholesale integration rewrites merely to reduce the test count.

For an authorized cleanup, reconcile scope against prior work, preserve unrelated edits, and implement supported decisions. Reassess candidates when detailed inspection reveals new facts. Explain materially revised decisions rather than reverting silently to incremental pruning. Complete independent candidates without blocking on uncertain ones.

## Completion

Summarize the independent strategy and comparison, with consistent counts and approximate volume before/after when applicable. Distinguish unique coverage from worthwhile coverage. State what was not inspected or empirically verified. Provide local commands if appropriate. Do not require further approval rounds for already authorized changes or execute tests without explicit permission.
