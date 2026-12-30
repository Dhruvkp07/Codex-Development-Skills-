# Codex workflow

Pick one job. Read only the linked section and the project files it needs.

## Paste this into Codex

```text
Use https://github.com/Dhruvkp07/Codex-Development-Skills-/blob/main/codex-workflow/README.md
as a guide for the current project. Goal: [outcome]. Preserve: [constraints].
Choose the shortest workflow that proves the result. Work in the current project only.
```

## Choose a job

| Job | Start here | Suggested setting |
| --- | --- | --- |
| Small fix or clear feature | [Build](PROMPTS.md#build) | Sol Medium |
| Unfamiliar codebase | [Map](PROMPTS.md#map) | Sol Medium |
| New product or change across services | [Plan](PROMPTS.md#plan) | Astra High |
| Full project | [End to end](PROMPTS.md#end-to-end) | Astra Medium |
| Failing test or regression | [Debug](PROMPTS.md#debug) | Astra Light |
| Independent check | [Review](PROMPTS.md#review) | Astra Medium |
| Shipping a milestone | [Release](PROMPTS.md#release) | Astra High |
| Change model or thread | [Handoff](PROMPTS.md#handoff) | Current model |

## Instructions for Codex

- Follow the target project's rules. Use this folder as a reference. Keep edits in the target project.
- For a clear change, implement and check it directly. For a larger change, define how to test success before splitting the work.
- Reuse existing docs. Fill only the [templates](templates/) that resolve a real question. Skip empty sections.
- Report what changed, checks run and remaining risks. State which checks you could not run and why.

## Switching models

Select the model yourself. These files do not switch it automatically. Start at Standard speed. Try Astra Light when Sol needs repeated corrections. Reserve the highest effort for a specific unresolved decision.

For a large feature, use Astra to [plan](PROMPTS.md#plan), Sol to [build](PROMPTS.md#build) one task at a time and Astra to [review](PROMPTS.md#review) the completed diff. Keep the same working tree or share the branch and commits.

For permanent rules, merge relevant lines from [AGENTS.template.md](templates/AGENTS.template.md) into the target project's `AGENTS.md`. See a [filled task](EXAMPLE.md).
