# Decision Rules

Apply the admission criteria in `../../pragmatic-testing/SKILL.md`, section 2, before considering how to preserve or improve a check. These rules do not expand the qualifying categories.

| Finding | Decision |
| --- | --- |
| Valid test of a distinct but ordinary, recoverable failure | Remove; uniqueness does not justify retention. |
| Important requirement already adequately protected by a manual review, validation, backup, or another check | Remove if the additional protection is unnecessary; assess whether the safeguard actually mitigates the risk. |
| Independent check for an unacceptable failure or essential recurring correctness requirement | Retain if effective, necessary, and minimal. |
| Incidental implementation assertion inside a qualifying test | Remove or simplify the assertion while preserving the necessary invariant. |
| Mock returns the expected answer, tautology, copied algorithm, or unreachable assertion | Remove ineffective check; recommend a replacement only if the underlying guarantee qualifies. |
| Multiple layers assert related behavior | Retain separate checks only when each adds necessary protection for a qualifying risk. |
| Brittle, expensive, or obsolete test | Remove unless it still qualifies; if it qualifies, prefer the cheapest durable repair. |
| Unknown requirement or genuinely uncertain high-consequence protection | Defer the specific decision and state what fact is missing. Do not extend the deferral to unrelated tests. |

## Assess evidence symmetrically

Trace inputs, execution boundaries and assertions against an independent expectation. Inspect real consumers and safeguards rather than inferring risk from a filename or the existence of a requirement. History can indicate maintenance activity, but test edits alone prove neither regressions nor false alarms. Static inspection can support a removal or retention decision without execution. Do not claim experimentally demonstrated equivalence from inspection.

## Preserve only justified guarantees

If a test fails admission, no replacement is necessary merely to preserve coverage. If a test provides necessary protection for a qualifying invariant, identify the surviving protection before removing it, or defer the change and report the trade-off. Avoid removing multiple checks on the mistaken assumption that each is covered by another. Do not confuse loss of a test assertion with retirement of the application's requirement.
