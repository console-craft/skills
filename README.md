# Skills

Personal skills, commands, and instructions for coding agents. The setup below uses OpenCode V2; other harnesses can use the Markdown with their own discovery and invocation rules.

## What's in this skills repo

### Skills

- [`architecture-documentation`](skills/architecture-documentation/SKILL.md) — create, maintain, and audit codebase architecture documentation.
- [`bro`](skills/bro/SKILL.md) — explicitly invoked clarification of the previous response in plain, actionable language.
- [`clarify-intent`](skills/clarify-intent/SKILL.md) — surfaces consequential ambiguity before planning or implementation.
- [`codebase-explanations`](skills/codebase-explanations/SKILL.md) — consistent templates for systems, locations, behavior, differences, and decisions.
- [`doop`](skills/doop/SKILL.md) — discover the Doop CLI for collaboration on a shared design canvas.
- [`patch-t3code`](skills/patch-t3code/SKILL.md) — **opt-in** workflow for checking stable T3 Code releases and building the customized Gruvcraft desktop app. The [Gruvcraft theme JSON](https://github.com/console-craft/dotfiles/blob/main/common/appearance/t3code-gruvcraft.json) lives in the separate dotfiles checkout.
- [`pr-review`](skills/pr-review/SKILL.md) — explicitly invoked PR review through intent, architecture, and correctness gates.
- [`remote-browser`](skills/remote-browser/SKILL.md) — opens a remote development app in your local browser using SSH forwarding, including separate API and hot-reload ports.
- [`visual-changes`](skills/visual-changes/SKILL.md) — interactive browser walkthroughs of PRs, branches, commits, and local diffs using a bundled HTML viewer.

`bro` and `pr-review` disable implicit invocation in both skill frontmatter and Codex metadata. `patch-t3code` disables it via Codex metadata only and is left out of the default install.

### Commands

- [`/bro`](commands/bro.md) — apply `bro` to the previous assistant response.
- [`/clarify-intent`](commands/clarify-intent.md) — clarify the current task or supplied arguments.
- [`/codebase-explanations`](commands/codebase-explanations.md) — explain the supplied codebase question.
- [`/prime`](commands/prime.md) — load a supplied local context file for the session.
- [`/pr-review`](commands/pr-review.md) — review the current PR or supplied input.

`/prime` is standalone; the other four commands load their corresponding skills.

### Instructions

- [`soul.md`](instructions/soul.md) — conversational tone and personalization for Ovi. It governs tone only; use your own version if you want different personalization.
- [`workflow-composition.md`](instructions/workflow-composition.md) — runs Clarify Intent before planning or implementing a change. Work pauses for consequential answers; after handoff, Superpowers owns workflow selection and sequencing. Ponytail keeps the implementation small within the required planning, debugging, testing, review, and verification gates. It also prefers T3 Code's built-in browser for collaboration, Playwright CLI for repeatable checks, and native search by default with Exa for niche research or cross-checks. Optional machine-local UI guidance is referenced but not bundled.

Machine-local model usage policy is separate and isn't bundled here.

### Skill dependencies

- `doop` needs the [Doop CLI](https://doop.design/docs/cli).
- `pr-review` uses the `codebase-explanations` Difference template.
- `remote-browser` needs SSH access from the browser machine to the development machine, directly or over a network such as Tailscale.
- `visual-changes` needs an authorized browser/rendering surface and network access to load its pinned Flowbite CSS and `@pierre/diffs` from CDNs. The viewer doesn't need a build step.

## Install

### Personal skills

Source: **this skills repo**. Clone it into a durable location, or reuse an existing clone. Link each **complete skill directory** into the target harness so its templates, references, and invocation metadata stay with `SKILL.md`. Update the clone to update the linked skills.

Review the files before enabling them. On OpenCode, choose one [global skill directory](https://opencode.ai/docs/skills#discovery), such as `~/.agents/skills`, and check the other discovery locations for duplicates. These examples create links without replacing existing entries; inspect any collisions and back up originals before migrating them.

```sh
repo="$HOME/src/skills"  # Set this to the absolute path of your permanent clone.
git clone https://github.com/console-craft/skills.git "$repo"  # Skip if already cloned.

skill_dir="$HOME/.agents/skills"
mkdir -p "$skill_dir"
for name in architecture-documentation bro clarify-intent codebase-explanations \
  pr-review remote-browser visual-changes; do
  ln -s "$repo/skills/$name" "$skill_dir/"
done
```

### OpenCode commands and instructions

Link the individual [command files](https://opencode.ai/docs/commands#markdown) and the shared instruction files you want to use. Install Superpowers and Ponytail before enabling `workflow-composition.md`.

```sh
config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/opencode"
mkdir -p "$config_dir/commands" "$config_dir/instructions"
for file in "$repo"/commands/*.md; do
  ln -s "$file" "$config_dir/commands/"
done
ln -s "$repo/instructions/soul.md" "$config_dir/instructions/"
ln -s "$repo/instructions/workflow-composition.md" "$config_dir/instructions/"
```

Merge the relevant paths into the existing [`instructions` array](https://opencode.ai/docs/instructions#configuration) in `opencode.json` or `opencode.jsonc`. Keep other settings and existing instruction entries, including any local model usage policy. Register each path once and adjust it if using a custom config directory or personal `soul.md`.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "~/.config/opencode/instructions/soul.md",
    "~/.config/opencode/instructions/workflow-composition.md"
  ]
}
```

In other harnesses, use their documented global locations and adapt command argument syntax, skill loading, and instruction registration. Verify explicit-only invocation and browser capabilities there. In the target harness, check that each skill and command resolves once and that configured instructions load; file links alone don't establish runtime discovery.

### Third-party workflows

- **Superpowers** provides the development workflows. On OpenCode V2 (2.0.4+), add `superpowers@git+https://github.com/obra/superpowers.git` to the existing `plugins` array and follow the [OpenCode setup and verification guide](https://github.com/obra/superpowers/blob/main/.opencode/INSTALL.md). For other harnesses, follow the [upstream installation instructions](https://github.com/obra/superpowers#installation).
- **Ponytail** helps keep changes small. On OpenCode V2, run `opencode plugin add @dietrichgebert/ponytail`. For other harnesses, use [Ponytail's installation guide](https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md).

### Tool-provided skills

- **Rex**, when installed, provides a skill for managing terminal sessions and panes. Run `rex skill setup --agent opencode` for OpenCode; add `--agent codex` or `--agent claude` for those harnesses if you use them. Rex also installs hooks where supported. See the [Rex CLI reference](https://www.superlogical.com/rex/docs/reference/cli#rex-skill-setup).
- **Playwright CLI**, when installed, provides a skill for repeatable browser automation and debugging. Run `playwright-cli install --skills=agents --global` for the shared `~/.agents/skills` directory, or `playwright-cli install --skills --global` for Claude Code. See the [Playwright CLI installation guide](https://github.com/microsoft/playwright-cli#installation) for the CLI itself and skill options.

Repository maintenance guidance lives in [AGENTS.md](AGENTS.md).
