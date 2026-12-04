# Maintaining this repository

See [README.md](README.md) for the public inventory, installation instructions, and external dependencies.

- Keep each skill in `skills/<name>/` with its `SKILL.md`, invocation metadata, and supporting files. Keep slash commands in `commands/` and persistent guidance in `instructions/`.
- When you add, rename, or remove a skill, command, or instruction, update the README and any affected links or wrappers. Keep references relative to their owning files where possible; preserve companion files and wrappers that depend on them.
- Preserve explicit-only invocation for `bro` and `pr-review` in both frontmatter and `agents/openai.yaml`; keep `patch-t3code` opt-in and preserve its Codex policy.
- Before handing off, verify changed relative links, skill IDs and frontmatter, invocation metadata, and command-to-skill references as applicable.
- Keep machine-local model policy, machine-specific paths, and secrets out of shared assets and installation examples.
