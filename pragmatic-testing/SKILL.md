---
name: pragmatic-testing
description: Decide whether permanent automated tests deserve to exist, design minimal justified checks, and diagnose test failures without chasing coverage or green runs. Use when considering, adding, changing, removing, or repairing tests during development. Use test-suite-audit for systematic suite rationalization and verify for verification alone.
---
# Pragmatic Testing

## Goal

Maintain working software, not a parallel implementation of the application. Default to fixing recoverable defects when discovered rather than maintaining permanent tests against hypothetical failures. Verification of a change does not imply permanent testing.

## 1. Scope and authority

Follow applicable repository instructions and accepted requirements. Investigation does not authorize edits; a failing test does not expand the task. Apply the admission criteria below to every permanent test decision, including regression tests after bug fixes. Do not introduce a test plan or separate report for routine changes.

Establish intended behavior from accepted requirements, user needs, independent examples, or actual consumer contracts. Current production code and existing assertions are evidence, not independent proof of correctness. Clarify consequential ambiguity rather than invent a requirement.

## 2. Permanent test admission

A permanent automated test is an exception. It must qualify under at least one category:

**A. Unacceptable consequences.** Identify a specific plausible defect, explain why discovery after occurrence is unacceptable (for example irreversible data loss, security compromise, or silent corruption of important data), and show how the proposed check meaningfully protects against it. Inconvenience, temporary incorrect output, and recoverable failures do not qualify merely because they are undesirable.

**B. Essential recurring correctness verification.** Identify an important, stable correctness requirement that could be violated while the application appears to operate normally. Establish an independent expected result or invariant, a recurring need for verification, and why normal operation, manual checks, or temporary verification cannot reasonably provide sufficient assurance. Complexity, determinism, or difficulty inspecting code alone does not qualify.

Every qualifying test must also be:

- Effective: detects the identified defect using an independent expectation.
- Necessary: adds protection not already adequately provided by other tests or operational safeguards.
- Minimal: the simplest maintainable check that provides the required protection.

If a test does not qualify, do not create it. Apply the same threshold to existing tests; existing coverage has no presumption of value. A documented requirement, prior bug, new feature, distinct architectural boundary, or coverage gap alone is insufficient. Accept ordinary recoverable regression risk. Do not require replacement coverage for a guarantee that does not warrant permanent testing.

## 3. Design and verification

Read `references/test-design.md` for consequential or ambiguous test design. Prefer independent examples of final outcomes at the smallest stable boundary that actually exercises the risk. Do not test internal structure, mocks, or intermediate values merely because they exist. Do not introduce production seams, frameworks, or elaborate fixtures just to enable tests.

Use existing verification, static inspection, manual checks, or temporary calculations for current-task assurance. A temporary check becomes permanent only if it independently passes section 2. Do not add regression tests automatically after a fix.

Use `verify` for verification scope. Do not execute tests or attempt to repair the execution environment without explicit user authorization. Provide local commands when empirical verification is appropriate. Static reasoning is sufficient to propose or implement justified test changes; distinguish it from demonstrated execution or effectiveness. Do not require mutation experiments, red-green runs, or a passing baseline to complete static work.

## 4. Handle failing tests

Use `debug` for causal diagnosis and `references/failure-triage.md` for ambiguous failures. Start with supplied failure output, intended behavior, relevant code, and test assertions.

Determine whether the application violates intended behavior, the expectation is obsolete or incorrect, the test is implementation-coupled, or the environment is responsible. Independently evaluate whether the test qualifies under section 2 before deciding to repair it. Fix an actual product defect when authorized, even if the test that exposed it does not qualify for retention.

Do not change working application behavior, weaken expectations, add skips, or alter runner configuration merely to obtain a passing result. If a check no longer qualifies, recommend or perform removal within authorization rather than automatically replacing it. If intent or safety is genuinely uncertain, identify the specific uncertainty and avoid unauthorized changes.

## 5. Finish

Report meaningful changes to permanent coverage, the qualifying risk or reason for removal, and any unverified conclusions in the ordinary completion summary. Provide focused local verification commands when useful. Do not claim tests passed or detected defects without evidence. Route suite-wide rationalization to `test-suite-audit` without expanding the current task.

## Attribution

This skill draws on and adapts concepts from [Testing Skill — Nick Perkins](https://github.com/nickperkins/testing-skill), [Evidence-Driven Testing](https://github.com/superpowers-agent/super-agents/blob/main/skills/evidence-driven-testing/SKILL.md), [Agent Skills — Anthony Poschen](https://github.com/AnthonyPoschen/agent-skills), [Superpowers — Writing Good Tests](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/writing-good-tests.md), and [Tests as Data](https://martinfowler.com/articles/tests-as-data.html). These concepts inform independent behavioral expectations, temporary verification, and durable test boundaries; the restrictive permanent-test admission policy is specific to this skill.
