# Codex Development Skills

A practical toolkit for delivering reliable software with Codex while keeping model usage and rework low.

Use Astra for difficult decisions and independent reviews, Sol for well-defined implementation, and automated tests to verify the results.

## Quick start

Open Codex in your target project and paste:

```text
Follow the relevant instructions from:
https://github.com/Dhruvkp07/Codex-Development-Skills-/blob/main/codex-workflow/README.md

Goal: [what you want to achieve]
Preserve: [existing functionality or constraints]

Use only the relevant prompts and templates. Implement and verify the outcome.
```

## Development workflow

| Stage | Suggested model | Guide |
| --- | --- | --- |
| Understand the codebase | Sol Medium | [Map](codex-workflow/PROMPTS.md#map) |
| Design a complex feature | Astra High | [Plan](codex-workflow/PROMPTS.md#plan) |
| Implement a defined task | Sol Medium | [Build](codex-workflow/PROMPTS.md#build) |
| Deliver a complete feature | Astra Medium | [End to end](codex-workflow/PROMPTS.md#end-to-end) |
| Investigate a failure | Astra Light | [Debug](codex-workflow/PROMPTS.md#debug) |
| Review changes independently | Astra Medium | [Review](codex-workflow/PROMPTS.md#review) |
| Verify release readiness | Astra High | [Release](codex-workflow/PROMPTS.md#release) |
| Switch models or conversations | Current model | [Handoff](codex-workflow/PROMPTS.md#handoff) · [Resume](codex-workflow/PROMPTS.md#resume) |

For small changes, start with Build and verify directly. For larger projects, plan the architecture, implement one testable task at a time, and review the resulting diff.

Select models manually using the Codex model picker. Use Standard speed and escalate reasoning only when the work requires it.

## Resources

| Resource | Purpose |
| --- | --- |
| [Workflow guide](codex-workflow/README.md) | Choose the right workflow and model |
| [Copy-paste prompts](codex-workflow/PROMPTS.md) | Reusable instructions for nine common tasks |
| [Project templates](codex-workflow/templates/) | Requirements, architecture, APIs, database, UI, roadmap and status |
| [AGENTS.md template](codex-workflow/templates/AGENTS.template.md) | Permanent rules for a target repository |
| [Task template](codex-workflow/templates/tasks/001.md) | Scope, acceptance criteria and verification |
| [Worked example](codex-workflow/EXAMPLE.md) | A testable rate editor task |

## Principles

- Read relevant files and reuse existing project documentation.
- Define observable success before making complex changes.
- Preserve working functionality and avoid unrelated refactoring.
- Use automated tests, lint, type checks and builds wherever applicable.
- Record decisions and progress before switching models or threads.
- Measure completed, verified work against total usage, including corrections.

These are reusable Markdown guides, not automatically installed Codex skills. Model recommendations are starting points and do not guarantee a particular usage saving.

## License

[MIT](LICENSE)
