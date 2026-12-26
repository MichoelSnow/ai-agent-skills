# Failure Triage

Use supplied failure output and static inspection by default. Do not execute tests or troubleshoot the runner without explicit authorization. A failed test is evidence of a discrepancy, not proof of a production defect.

## Diagnose before changing

1. Identify the failed expectation, input, actual result, and relevant changes. Group failures with a shared cause.
2. Establish intended behavior independently of both the current code and test. Distinguish a real defect from an authorized behavior change, a wrong expectation, incidental implementation coupling, or an environment problem.
3. Apply the permanent-test admission criteria in `../SKILL.md` even if the test has historically passed or found a real bug.
4. Choose the response within authorization:
   - Actual defect: fix application behavior; retain the check only if it qualifies for permanent testing.
   - Correct application with an obsolete or brittle test: remove if it does not qualify; otherwise repair the smallest meaningful assertion.
   - Environment failure: report the cause or uncertainty; do not alter code or runner merely to obtain a green result.
   - Unclear intent or consequential safety: identify the unresolved fact and defer the affected change if necessary.

A test that fails for a harmless refactor is not automatically worthless, but a distinct assertion is not automatically worth retaining. Do not require replacement of protection that does not meet the admission threshold. Never erase evidence of an actual unresolved application defect by removing its test without reporting the defect.

## Finish

State the supported cause, the chosen action, and any remaining uncertainty. Provide local commands if useful. Do not represent static findings as executed results. Avoid speculative repair loops and unrelated test maintenance.
