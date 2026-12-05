---
name: doop
description: Use when the user asks to work with Doop or collaborate with someone on a shared design canvas, such as reviewing frames, iterating on designs, or responding to canvas feedback.
---

# Doop

Run `doop guide` from the working directory and follow the guide from the installed CLI. For a server specified in the task, run `doop guide --server <origin>`. If the CLI reports an authentication error, report which server needs sign-in before proceeding. If `doop` is unavailable, report that and point to the [Doop CLI docs](https://doop.design/docs/cli).

Use the requested Doop canvas or the repository’s existing `.doop/config.json`. If neither identifies the canvas, ask which one to use before linking or editing a canvas. Create or update `.doop/config.json` only when intentionally linking that repository to a canvas.

This user-level skill provides discovery without `doop init` in each repository. Keep server selection scoped to the task or linked repository; leave global server and account settings alone.
