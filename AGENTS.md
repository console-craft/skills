# Maintaining this repository

See [README.md](README.md) for the public inventory, installation instructions, and external dependencies.

- Target Claude Code and Codex. Keep installation guidance and invocation metadata scoped to those two harnesses.
- Keep each skill in `skills/<name>/` with its `SKILL.md`, invocation metadata, and supporting files. Keep persistent guidance in `instructions/`.
- When you add, rename, or remove a skill or instruction, update the README and any affected links. Keep references relative to their owning files where possible; preserve companion files that depend on them.
- Preserve explicit-only invocation for `bro` and `pr-review` in both frontmatter and `agents/openai.yaml`.
- Docs describe the current or intended state. Don't add dated narratives, change logs, task logs, or "previously" / "no longer" phrasing; history belongs in Git, PRs, and threads. Content that is about handling history, such as follow-up reviews or revision comparisons, is fine.
- Before handing off, verify changed relative links, skill IDs and frontmatter, and invocation metadata as applicable.
- Keep machine-local model policy, machine-specific paths, and secrets out of shared assets and installation examples.
