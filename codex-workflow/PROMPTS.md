# Copy one prompt

Replace the brackets. If the goal is already clear, use it directly.

## Map

```text
Trace [feature] from entry point to stored data and back. Record actual paths,
key functions, tests and commands in docs/PROJECT_MAP.md. Label unknowns.
Skip unrelated folders. Leave application code unchanged.
```

## Plan

```text
Plan [goal] around [constraints]. Inspect relevant code first. Define success,
resolve key trade-offs and identify affected interfaces. Split work into
ordered tasks with paths, edge cases and checks. Save the plan in docs/ROADMAP.md
and the first ready task in docs/tasks/001.md. Stop before implementation.
```

## Build

```text
Implement [task file or outcome]. Follow existing patterns and preserve
[behaviour]. Add a regression test where practical. Run focused checks first,
then relevant integration checks. Fix failures caused by the change.
Report the diff summary, results and open risks.
```

## End to end

```text
Deliver [goal] within [constraints]. Inspect the existing project, define
acceptance checks, then implement in small working steps. Verify each step.
Finish with the full user journey, relevant build and a review of the diff.
Fix confirmed regressions. Report evidence and anything still unverified.
Keep changes local unless publishing is explicitly requested.
```

## Debug

```text
Reproduce [failure]. Compare expected and actual behaviour. Trace the first
incorrect value or decision. Add a failing test when feasible, apply the
smallest reliable fix and rerun it. If blocked, give the evidence and next
diagnostic step. Avoid speculative rewrites.
```

## Review

```text
Review [diff or commit range] against [acceptance criteria]. Check affected
callers, permissions, data integrity and tests. Report concrete issues by
severity with file, line, impact and a way to verify. State coverage gaps.
If clean, say so. Leave code unchanged.
```

## Release

```text
Verify [milestone] against its acceptance checks. Run relevant tests and
production build. Check critical flows, configuration, migrations and rollback
where applicable. Separate blockers from untested risks. Give a go or hold
decision with evidence. Do not deploy.
```

## Handoff

```text
Update docs/STATUS.md in 12 lines or fewer. Include the goal, branch and
commit, uncommitted changes, decisions, checks and failures, and the next
action with paths. Replace stale status. Omit secrets and raw logs.
```

## Resume

```text
Read docs/STATUS.md and compare it with the current branch and diff.
Resolve stale assumptions using the code. Continue the next task, verify
the result and update status. Avoid repeating completed work.
```
