# AI Agent Skills

Central repository for reusable Agent Skills shared across Codex and Claude Code.

The goal is to maintain one version-controlled source of truth for skills so improvements automatically propagate to every local project that uses them.

## Repository Layout

```text
ai-agent-skills/
├── README.md
├── skill_authoring_guide.md
├── clarify/
│   └── SKILL.md
├── debug/
│   └── SKILL.md
└── ...
```

Each skill should follow the conventions in `skill_authoring_guide.md`.

## Installation

Clone this repository into your Git directory:

```bash
cd ~/git
git clone <repository-url> ai-agent-skills
```

The examples below assume the repository lives at:

```text
~/git/ai-agent-skills
```

## Link Skills to Codex and Claude Code

Codex and Claude Code may already use their own `skills` directories. Do **not** replace those directories wholesale.

Instead, create a symlink for each custom skill from this repository into both agents' skill directories.

Create the parent directories if needed:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
```

The links can be created or refreshed safely with:

```bash
python3 link_skills.py
```

The script discovers top-level directories containing `SKILL.md`. Existing
links from this repository are skipped. Other entries with the same skill name
produce warnings and are left untouched; the script continues processing and
exits with a nonzero status if any conflicts occur.

For each skill in this repository, create links such as:

```bash
ln -s ~/git/ai-agent-skills/clarify ~/.codex/skills/clarify
ln -s ~/git/ai-agent-skills/clarify ~/.claude/skills/clarify

ln -s ~/git/ai-agent-skills/debug ~/.codex/skills/debug
ln -s ~/git/ai-agent-skills/debug ~/.claude/skills/debug
```

The resulting structure should look like:

```text
~/.codex/skills/
├── .system/        # Codex-managed built-in skills; leave untouched
├── clarify -> ~/git/ai-agent-skills/clarify
└── debug   -> ~/git/ai-agent-skills/debug

~/.claude/skills/
├── clarify -> ~/git/ai-agent-skills/clarify
└── debug   -> ~/git/ai-agent-skills/debug
```

## Existing Skills

Before creating a symlink, check whether that skill name already exists:

```bash
ls -la ~/.codex/skills
ls -la ~/.claude/skills
```

Do not overwrite:

- Codex-managed `.system/` content
- existing real directories
- unrelated existing symlinks

If a name conflict exists, resolve it manually before creating the link.

## Verify the Setup

Check the created links:

```bash
ls -l ~/.codex/skills
ls -l ~/.claude/skills
```

Each custom skill should resolve to its directory inside:

```text
~/git/ai-agent-skills/
```

For example:

```text
clarify -> /home/<user>/git/ai-agent-skills/clarify
debug   -> /home/<user>/git/ai-agent-skills/debug
```

## Updating Skills

Because both agents point directly to this repository, changes to a skill are immediately available through both symlinked locations.

To receive updates from Git:

```bash
cd ~/git/ai-agent-skills
git pull
```

Local edits can be committed and pushed normally:

```bash
git add .
git commit -m "Refine agent skills"
git push
```

Other machines can then receive the changes with `git pull`.

## Adding a New Skill

Add the new skill directory to this repository and create corresponding symlinks for Codex and Claude Code:

```bash
ln -s ~/git/ai-agent-skills/<skill-name> ~/.codex/skills/<skill-name>
ln -s ~/git/ai-agent-skills/<skill-name> ~/.claude/skills/<skill-name>
```

Do not copy the skill into the agent-specific directories. The repository should remain the single source of truth.

## Adding a New Machine

On each machine:

1. Clone this repository to `~/git/ai-agent-skills`.
2. Ensure `~/.codex/skills` and `~/.claude/skills` exist.
3. Create per-skill symlinks into both directories.
4. Verify the links resolve to this repository.

No skills need to be copied into individual project repositories unless a skill is genuinely project-specific.

## Scope

This repository should contain reusable workflows that describe **how an agent should work**.

Project-specific facts, architecture decisions, environment constraints, and repository conventions should remain in the relevant project's `AGENTS.md`, `CLAUDE.md`, or project documentation.


## Skill Invocation by Use Case

### 1. Repository-wide test suite audit

**Use Case**: Evaluating whether an existing test suite is proportionate to a project's needs.  
**Skill**: test-suite-audit

```
Use the `test-suite-audit` skill to perform a zero-based assessment of this repository's automated test suite.

Assume no automated tests currently exist. Determine the smallest maintainable testing strategy that would provide reasonable confidence given the project's actual functionality, usage, risks, and consequences of failure. Compare that strategy against the existing suite.

Evaluate marginal regression protection, maintenance burden, implementation coupling, redundancy, and existing manual or operational safeguards.

Identify opportunities to retain, simplify, consolidate, replace, or remove tests, as well as any consequential gaps in coverage. Quantify the existing suite and estimated opportunities for reduction where practical.

Do not assume existing tests or documented requirements automatically justify permanent automated coverage. Do not pursue arbitrary reduction targets.

Perform a read-only static audit using application code, test code, documentation, and Git history. Do not execute tests or modify files.

Provide actionable recommendations grouped by functional area, including expected maintenance benefits and protection that would be lost.
```

### 2. Implementing test suite cleanup

**Use Case**: After reviewing and approving an audit's recommendations.   
**Skills**: test-suite-audit and pragmatic-testing


```
Use the `test-suite-audit` and `pragmatic-testing` skills to implement the approved test suite cleanup recommendations.

Scope: [functional area or approved recommendations].

Reduce ongoing maintenance costs while preserving meaningful regression protection. Retain valuable existing tests where practical, remove low-value tests, consolidate redundant coverage, and replace implementation-specific assertions only where justified.

Treat proposed test counts as estimates rather than targets. Avoid unnecessary rewrites, complex replacement tests, and new testing infrastructure.

You are authorized to modify and remove tests and associated fixtures within the specified scope. Do not modify production code or unrelated tests.

Perform the work through static analysis. Do not execute tests or troubleshoot the testing environment.

Report the before and after test counts and code volume, behavioral guarantees retained, protection intentionally removed, unresolved concerns, and exact commands for local verification.
```


### 3. Creating or updating tests during development

**Use Case**: Ordinary feature development, refactoring, or bug fixes.  
**Skills**: pragmatic-testing

```
Use the `pragmatic-testing` skill to evaluate the testing needs of this change.

Determine whether any permanent automated test additions or modifications are justified by meaningful regression risks and existing coverage.

Prefer existing behavioral coverage and temporary or manual verification where sufficient. Do not create tests merely because code changed. Do not test incidental implementation details or pursue coverage targets.

Make only justified test changes within the scope of the implementation.

Do not execute tests. Provide the appropriate local verification commands and briefly explain any permanent test additions, modifications, or removals.
```


### 4. Diagnosing failing tests

**Use Case**: When you have run tests locally and received failures.  
**Skills**: pragmatic-testing and debug

```
Use the `pragmatic-testing` and `debug` skills to investigate the supplied test failures.

Establish intended application behavior independently of the current implementation and test expectations.

For each failure, determine whether it represents a genuine application defect, an intentional behavior change, an obsolete or brittle test, or an environmental issue.

Evaluate whether the failing test still warrants permanent inclusion before recommending its repair.

Do not modify working application behavior solely to satisfy a test. Do not weaken assertions merely to obtain a passing result.

Perform static analysis using the supplied failure output, application code, test code, documented requirements, and relevant Git history.

Do not execute tests or modify files. Report the root cause, supporting evidence, and recommended resolution for each failure or related group of failures.
```