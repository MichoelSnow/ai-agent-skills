---
name: test-suite-audit
description: Reassess permanent automated tests from first principles and remove unnecessary testing obligations. Use for test bloat, repeated test-only failures, pruning, consolidation, or systematic test suite rationalization. Use pragmatic-testing for individual test lifecycle decisions and verify for execution of checks.
---
# Test Suite Audit

## Goal

Reduce the total cost of maintaining working software by accepting ordinary recoverable regression risk. Permanent automated testing is exceptional protection, not a default requirement. Existing coverage is not a baseline to preserve.

## 1. Scope and authorization

Determine the requested area and whether the task is assessment or cleanup. Assessment alone is read-only. Explicit cleanup permits bounded test and associated fixture edits, not production changes or unrelated infrastructure changes. Preserve existing user work.

Use static inspection of requirements, application code, tests, operational safeguards, and relevant history. Do not execute tests or troubleshoot their environment without explicit user authorization. Lack of execution is not a blocker to recommendations or authorized static cleanup. Report what remains empirically unverified.

## 2. Establish an independent testing strategy first

For the requested scope, assume no permanent tests exist. Examine the actual product, its usage, failure consequences, and existing manual or operational safeguards before evaluating individual test files. Identify only the specific defects or correctness requirements that merit permanent protection under the admission criteria below. State explicitly what ordinary recoverable risks the strategy accepts.

For a broad audit, read `references/audit-workflow.md`. Produce an independent strategy by functional area, not a reformulation of current coverage. Do not assign a target number of tests before inspecting actual candidate checks. For a narrow cleanup, perform this reasoning proportionately without a separate plan.

## 3. Apply the permanent-test admission criteria

Use the authoritative criteria in `../pragmatic-testing/SKILL.md`, section 2. Read that section before classifying tests. In brief, a permanent test must protect against unacceptable consequences of discovering a defect after occurrence, or satisfy an essential recurring correctness verification need; in either case it must be effective, necessary, and minimal.

Compare actual tests against the independent strategy. For each retained test or genuinely equivalent group, identify the qualifying risk, the defect detected, and its additional protection after accounting for other checks and safeguards. Distinct functionality, documented requirements, separate architectural boundaries, historical tests, and past bugs do not themselves establish eligibility. A recoverable regression may be deliberately left untested.

Do not require replacement coverage for risks that do not qualify. Do not demand empirical proof that a test is unnecessary while treating its value as established by existence. Use proportionate static evidence for both retention and removal. Read `references/decision-rules.md` for classification details.

## 4. Classify and act

- Retain: passes admission and already provides a suitably minimal check.
- Remove: fails admission, is ineffective, or adds no necessary protection.
- Simplify: qualifies but has avoidable complexity or implementation coupling.
- Consolidate: a smaller set provides the necessary qualifying protection.
- Replace: qualifying protection requires a different boundary or independent expectation; justify the replacement cost.
- Defer: a specific unresolved fact about intent, safety, or effectiveness prevents a defensible decision. Do not use generic uncertainty or missing execution as a reason to preserve everything.

Favor deletion over replacement when the underlying risk is accepted. Favor retaining a simple qualifying test over an expensive rewrite. Do not combine tests into oversized scenarios merely to reduce counts. Identify consequential gaps separately; an audit does not authorize new tests by itself.

If cleanup is authorized, carry out supported changes within scope. Do not silently abandon actionable recommendations: if detailed review changes a decision, explain the specific reason. Do not remove established, effective protection for an unacceptable risk merely because the replacement is expensive; report any such trade-off for the user to decide. No mutation experiment or passing baseline is a prerequisite for static cleanup.

## 5. Report and finish

Provide the independent minimum strategy, actual inventory, decisions by functional area, concrete cleanup candidates, intentionally accepted risks, and remaining uncertainty. Distinguish actionable changes grounded in inspected tests from conceptual estimates. For completed cleanup, compare before/after counts consistently and explain material departures from the proposed strategy. Provide appropriate local verification commands, but do not claim execution, equivalence, or improved defect detection without evidence.

No target reduction or coverage percentage is required. A recommendation to retain all tests is valid only if supported by the admission analysis, not by a description of what the tests cover.

## Attribution

This skill draws on and adapts concepts from [RusticStack — Prune Tests](https://github.com/RusticStack/skills), [Agent Skills — Anthony Poschen](https://github.com/AnthonyPoschen/agent-skills), [Testing Skill — Nick Perkins](https://github.com/nickperkins/testing-skill), [Testing Best Practices — Adewale](https://github.com/adewale/testing-best-practices), and [Tests as Data](https://martinfowler.com/articles/tests-as-data.html). These concepts inform evidence-based pruning and behavioral test quality; the zero-based strategy and restrictive admission policy are specific to this skill.
