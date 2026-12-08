# Skills

Personal skills and instructions for Claude Code and Codex.

## What's in this skills repo

### Skills

- [`architecture-documentation`](skills/architecture-documentation/SKILL.md) — create, maintain, and audit codebase architecture documentation.
- [`bro`](skills/bro/SKILL.md) — explicitly invoked clarification of the previous response in plain, actionable language.
- [`clarify-intent`](skills/clarify-intent/SKILL.md) — surfaces consequential ambiguity before planning or implementation.
- [`codebase-explanations`](skills/codebase-explanations/SKILL.md) — consistent templates for systems, locations, behavior, differences, and decisions.
- [`doop`](skills/doop/SKILL.md) — discover the Doop CLI for collaboration on a shared design canvas.
- [`pr-review`](skills/pr-review/SKILL.md) — explicitly invoked PR review through intent, architecture, and correctness gates.
- [`remote-browser`](skills/remote-browser/SKILL.md) — opens a remote development app in your local browser using SSH forwarding, including separate API and hot-reload ports.
- [`visual-changes`](skills/visual-changes/SKILL.md) — interactive browser walkthroughs of PRs, branches, commits, and local diffs using a bundled HTML viewer.

`bro` and `pr-review` disable implicit invocation in both skill frontmatter and Codex metadata (`agents/openai.yaml`). Invoke them by name, for example `/bro` in Claude Code or `$bro` in Codex.

### Instructions

- [`soul.md`](instructions/soul.md) — conversational tone and personalization for Ovi. It governs tone only; use your own version if you want different personalization.
- [`workflow-composition.md`](instructions/workflow-composition.md) — runs Clarify Intent before planning or implementing a change. Work pauses for consequential answers; after handoff, normal engineering work continues. It also prefers T3 Code's built-in browser for collaboration, Playwright CLI for repeatable checks, and native search by default with Exa for niche research or cross-checks. Optional machine-local UI guidance is referenced but not bundled.

The setup also loads a model usage policy. That policy is a machine-local file you provide; it isn't part of this repo.

### Skill dependencies

- `doop` needs the [Doop CLI](https://doop.design/docs/cli).
- `pr-review` uses the `codebase-explanations` Difference template.
- `remote-browser` needs SSH access from the browser machine to the development machine, directly or over a network such as Tailscale.
- `visual-changes` needs an authorized browser/rendering surface and network access to load its pinned Flowbite CSS and `@pierre/diffs` from CDNs. The viewer doesn't need a build step.

## Install

Both harnesses share one hub under `~/.agents`. Skills and instructions are linked there once, and each harness reads them from the hub:

```text
~/.agents/
  skills/<name>                     -> <repo>/skills/<name>, or a pinned third-party checkout
  instructions/
    soul.md                         -> <repo>/instructions/soul.md
    workflow-composition.md         -> <repo>/instructions/workflow-composition.md
    model-usage-policy.md           machine-local file you provide

~/.claude/
  skills/<name>                     -> ../../.agents/skills/<name>
  rules/soul.md                     -> ~/.agents/instructions/soul.md
  rules/workflow-composition.md     -> ~/.agents/instructions/workflow-composition.md
  settings.json                     hooks inject model-usage-policy.md

~/.codex/
  hooks.json                        hooks inject all three instruction files
```

Codex discovers skills in `~/.agents/skills` natively. Claude Code reads `~/.claude/skills`, so each skill gets a relative link back to the hub.

Review the files before enabling them. The commands below create links without replacing existing entries; inspect any collisions and back up originals before you replace them.

### Shared skills

Clone this repo into a durable location, or reuse an existing clone. Link each **complete skill directory** so its templates, references, and invocation metadata stay with `SKILL.md`. Update the clone to update the linked skills.

```sh
repo="$HOME/src/skills"  # Set this to the absolute path of your permanent clone.
git clone https://github.com/console-craft/skills.git "$repo"  # Skip if already cloned.

mkdir -p "$HOME/.agents/skills"
for path in "$repo"/skills/*/; do  # Or list only the skills you want.
  ln -s "${path%/}" "$HOME/.agents/skills/"
done
```

Third-party skills use the same pattern: check them out at a pinned commit and link their skill directories into `~/.agents/skills`.

### Shared instructions

```sh
mkdir -p "$HOME/.agents/instructions"
ln -s "$repo/instructions/soul.md" "$repo/instructions/workflow-composition.md" \
  "$HOME/.agents/instructions/"
```

Then create `~/.agents/instructions/model-usage-policy.md` as a regular file containing your own model usage policy. Keep it out of this repo. Both harnesses expect all three files to exist.

To use a different `soul.md`, put your own regular file at `~/.agents/instructions/soul.md` instead of the link.

### Claude Code

Link every hub skill into `~/.claude/skills`, and the two shared instruction files into `~/.claude/rules`, which Claude Code loads as user-level rules:

```sh
mkdir -p "$HOME/.claude/skills" "$HOME/.claude/rules"
for path in "$HOME"/.agents/skills/*; do
  target="$HOME/.claude/skills/${path##*/}"
  [ -e "$target" ] || [ -L "$target" ] || ln -s "../../.agents/skills/${path##*/}" "$target"
done
ln -s "$HOME/.agents/instructions/soul.md" "$HOME/.agents/instructions/workflow-composition.md" \
  "$HOME/.claude/rules/"
```

Re-run the skill loop whenever you add a skill to `~/.agents/skills`.

The model usage policy is injected by hooks, so it reaches both sessions and subagents. Merge these entries into the `hooks` object in `~/.claude/settings.json`, keeping any hooks you already have. They need `jq`.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq --rawfile policy \"$HOME/.agents/instructions/model-usage-policy.md\" '{hookSpecificOutput: {hookEventName: .hook_event_name, additionalContext: $policy}}'"
          }
        ]
      }
    ],
    "SubagentStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "jq --rawfile policy \"$HOME/.agents/instructions/model-usage-policy.md\" '{hookSpecificOutput: {hookEventName: .hook_event_name, additionalContext: $policy}}'"
          }
        ]
      }
    ]
  }
}
```

### Codex

Codex needs no skill links. It loads the instructions through hooks in `~/.codex/hooks.json`: SessionStart prints all three instruction files, and SubagentStart prints the model usage policy. Merge these entries with any hooks you already have:

```json
{
  "description": "Load the shared personal and engineering instructions.",
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume|clear|compact|fork",
        "hooks": [
          {
            "type": "command",
            "command": "dir=\"$HOME/.agents/instructions\"; cat -- \"$dir/soul.md\" \"$dir/workflow-composition.md\" \"$dir/model-usage-policy.md\"",
            "statusMessage": "Loading shared agent instructions"
          }
        ]
      }
    ],
    "SubagentStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "cat -- \"$HOME/.agents/instructions/model-usage-policy.md\"",
            "statusMessage": "Loading shared model usage policy"
          }
        ]
      }
    ]
  }
}
```

Codex trusts hooks by hash. Any edit to `hooks.json` changes the hash, so review and approve the hooks with `/hooks` in Codex after each edit.

### Verify

In each harness, check that every skill resolves exactly once, with no duplicates from other discovery locations, and that the instructions and policy load in sessions and subagents. File links alone don't establish runtime discovery. Confirm that `bro` and `pr-review` only run when invoked explicitly.

### Tool-provided skills

- **Rex**, when installed, provides a skill for managing terminal sessions and panes. Run `rex skill setup --agent claude` and `rex skill setup --agent codex`. Rex also installs hooks where supported. See the [Rex CLI reference](https://www.superlogical.com/rex/docs/reference/cli#rex-skill-setup).
- **Playwright CLI**, when installed, provides a skill for repeatable browser automation and debugging. Run `playwright-cli install --skills=agents --global` to install it into `~/.agents/skills`, then re-run the Claude Code skill loop. See the [Playwright CLI installation guide](https://github.com/microsoft/playwright-cli#installation) for the CLI itself and skill options.

Repository maintenance guidance lives in [AGENTS.md](AGENTS.md).
