---
name: doop
description: Use when the user asks to work with Doop or collaborate with someone on a shared design canvas, such as reviewing frames, iterating on designs, or responding to canvas feedback.
---

# Doop

Identify the canvas and its server from the request or the repository’s existing `.doop/config.json`. Ask about any missing target details rather than assuming a hosted server.

Run `doop guide` from the working directory, passing `--server <origin>` to select the confirmed server. If Doop reports a missing or rejected agent key, ask the user to sign in to that server using the [Doop CLI docs](https://doop.design/docs/cli), then retry the guide. Keep credentials out of chat and commits. If `doop` is unavailable, report that and point to the same docs.

When sharing links to a local Doop canvas, page, or frame in chat, use `127.0.0.1` as the host instead of `localhost`. Preserve the scheme, port, path, query, and fragment. Keep using the configured authenticated origin for CLI commands.

Create or update `.doop/config.json` only when intentionally linking that repository to a canvas. Use this user-level skill instead of per-repo discovery via `doop init`; leave global server and account settings alone.
