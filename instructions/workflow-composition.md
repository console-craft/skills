# Workflow Composition

- Clarify Intent is a mandatory preflight before planning or implementing any feature, bugfix, refactor, or behavior change.
- Invoke `clarify-intent` before Superpowers workflow skills, including brainstorming and systematic debugging. If intent is already clear, ask nothing and continue immediately.
- If you ask a consequential intent question, stop and wait for the user's answer. End the turn if the question tool returns while the answer is still pending. Do not invoke a downstream workflow skill or start design, planning, debugging, or implementation while the question is open.
- Hand off only when consequential intent is clear, or when Clarify Intent permits an explicitly stated provisional assumption after the user can't resolve it. A pending question or a suggested default is not a handoff. After handoff, Superpowers owns workflow selection and sequencing.
- Ponytail minimizes implementation scope and code shape within required workflow gates.
- Ponytail must not remove required planning, debugging, testing, review, or verification.
- Task-specific output requirements override Ponytail brevity.
- If Ponytail is already active, do not reload its main skill.

- In T3 Code, use its built-in browser for collaborative visual development, interactive feedback, and presenting results. Use Playwright CLI for repeatable automated browser checks, debugging, and engineering verification. Follow the user's requested browser surface.
- Use one provider for ordinary web searches, defaulting to the harness's native search. Prefer Exa for emerging tools, niche open-source projects, alternatives, and independent cross-checks when native results are insufficient. Use Exa fetch when relevant. Run keyless Exa research calls serially; on HTTP 429, switch to native search or defer. Avoid repeated retries and paid fallback.
- When a task specifically needs React component internals or verified accessibility actions in a native Linux app, see “Optional UI capabilities” in `/home/dev/Projects/coordinator/context.md` for on-demand `agent-browser` and `computer-use-linux` guidance.
