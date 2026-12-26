# Test Design

Use the permanent-test admission criteria in `../SKILL.md` before selecting a test boundary. The examples below illustrate those criteria; they are not a list of required coverage.

| Situation | Default decision |
| --- | --- |
| Routine UI, navigation, styling, recoverable API failure | Verify current behavior as needed; no permanent test by default. |
| Bug fix with an obvious, recoverable failure | Fix the bug; no automatic regression test. |
| Destructive migration, unauthorized access, silent overwrite of important records | Consider category A; test the actual safety invariant, not incidental implementation. |
| Recommender scoring or aggregation that can silently produce plausible but mathematically incorrect output | Consider category B if the requirement is important, stable, independently specified, and requires recurring verification. |
| Internal scoring weights, SQL shape, mock call order, log formatting | Omit unless the specific assertion itself is necessary to protect a qualifying invariant. |
| Large one-time data validation or calculation | Temporary automated verification; do not retain merely because automation was useful. |

## Independent expectations

Use hand-calculated examples, independently specified invariants, known fixtures, or explicit consumer requirements. Do not calculate expected results by repeating the same production algorithm. For a recommender, a small representative dataset with independently calculated scores and ordering may establish the intended mathematical behavior. Test repeatability only when deterministic output is an actual requirement, and control inputs, configuration, and randomness as appropriate. Such tests do not establish subjective recommendation quality or exhaustive mathematical correctness.

## Select the boundary

Choose the smallest stable interface that exercises the qualifying defect. A final scoring result can replace assertions about intermediate computations if it protects the same required invariant. A security or persistence check may need a real boundary; a mock that supplies the expected answer does not establish that the boundary works. Do not add an independent test at every architectural layer. Different layers or failure modes justify separate tests only when each independently passes the admission criteria.

Prefer concise, independently diagnosable checks over giant scenarios, unnecessary parameter combinations, or elaborate fixture systems. Reuse existing tooling. Static inspection can establish why a test should detect a defect; only actual evidence establishes that it did. Experiments are optional and require explicit execution authorization.
