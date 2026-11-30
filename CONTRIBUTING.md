# Contributing

Thanks for helping improve the AI Engineering Workflow. This project is an **experimental, manual-first framework**; evidence from real coding-agent runs is more valuable than adding instructions without a use case.

## Before opening an issue

Please include:

- The coding provider and version (Codex, Claude Code, or Gemini CLI), and whether skills/subagents were enabled.
- The task type and an **anonymized** example prompt or ticket.
- Expected behavior, observed behavior, and which workflow or skill file was involved.
- Safe reproduction steps, actual verification output, and any environment blockers.

**Never post API keys, proprietary source code, private Jira content, customer records, or secrets.** Minimize sensitive logs and redact examples.

## Proposing a change

1. Describe the problem and link the relevant workflow stage, policy, or skill.
2. Make the **smallest coherent change** and keep the shared workflow authoritative. Do not introduce a second competing process inside a skill.
3. Update affected examples, docs, or scenario tests if behavior changes.
4. Verify Markdown links, diagrams, and skill metadata; describe any runtime tests actually performed and what remains untested.
5. Open a focused PR explaining the user impact and any new approvals or risks.

Avoid adding new skills, scripts, or templates unless a repeated use case demonstrates a need. Project-specific facts belong in the adopting project's profile, not in the shared framework.
