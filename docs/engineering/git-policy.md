# Jev Git Policy

## Branching

Application or engineering changes begin from current `main` unless a task explicitly names another base.

Use a dedicated sub-branch for each coherent task and deliver every repository change through a pull request. Never commit or push directly to `main`.

Example:

```text
chore/omp-2-governance
fix/mobile-regression
feat/example-change
```

## Commit rules

A commit is an implementation artifact, not proof of correctness.

Before creating a commit:

- inspect `git status --short`;
- inspect `git diff`;
- verify only intended files changed;
- run the task's required checks;
- report the exact verification performed.

Prefer focused commits with messages describing the actual change.

## Push and merge

Within the authorized task, Codex may create the task branch, make focused commits, push the branch, and open a pull request.

Owner authorization is required to push to any other protected branch. OMP handoffs stop before merge.

Merge to `main` requires explicit Project Owner approval on record. Record approval as a GitHub approval review or explicit approval comment by the Project Owner on the pull request. CI, agent review, and advisory feedback carry no merge authority.

## PR handoff

A completed implementation should hand off:

```text
branch
base SHA
head SHA
changed files
verification evidence
remaining risks
PR URL
```

The Senior Engineer is responsible for the evidence and integrated diff and uses an independent internal reviewer for material changes. The Project Owner may request optional ChatGPT advisory review of the report or explicitly request independent verification.

## Governance changes

Changes to the [Jev engineering governance contract](omp-2.0-governance.md) follow the same pull request and approval process.

No model may silently weaken governance by editing its own rules as part of an unrelated implementation task.

