# Repository guide

| Location | Purpose |
| --- | --- |
| [`.agents/skills/codex-do-everything/SKILL.md`](../.agents/skills/codex-do-everything/SKILL.md) | Entry point and rules for selecting the relevant guidance |
| [`references/`](../.agents/skills/codex-do-everything/references/service-delivery.md) | Task-specific guidance inside the skill from planning through operation |
| [`assets/`](../.agents/skills/codex-do-everything/assets/service-brief.md) | Templates inside the installable skill |
| [`agents/openai.yaml`](../.agents/skills/codex-do-everything/agents/openai.yaml) | Display metadata and example request for Codex |
| [`docs/`](getting-started.md) | Installation, workflows, maintenance, and README artwork |
| [`evals/scenarios.md`](../evals/scenarios.md) | Representative requests and the outcomes to verify |
| [`SOURCES.md`](../SOURCES.md) and [`licenses/`](../licenses/oddmash-catalog.txt) | Upstream revisions, attribution, and notices |

Ship the entire `.agents/skills/codex-do-everything/` directory together. Keep instructions, references, and templates the skill needs at runtime within that folder. Keep documentation for repository readers under `docs/`.

## Validate a change

1. Check the skill frontmatter and its reference links. Run the bundled skill validator against the skill directory when available.
2. Check relative links and run `git diff --check`. For newly adapted upstream guidance, record the source revision and decision in [Sources](../SOURCES.md).
3. Choose a matching [evaluation scenario](../evals/scenarios.md) and use the same request, data, and permissions before and after the change. Record the references loaded, observable result, and reproduction steps.
4. Report what was checked by reading the files, what ran successfully, and what was verified in a preview or production environment. Report any expected outcome that could not be tested.

Follow the repository's [work instructions](../AGENTS.md) for commits and remote changes.
