# Validation results

## Shared setup for all providers

The same documented shell block was exercised in disposable application directories for Codex, Claude Code and Gemini CLI, in all seven nonempty provider combinations. A second identical run preserved the tree in each case. All six orders of adding providers one at a time produced the intended files. The existing application README and project profile were preserved. Seven collision or invalid-input cases stopped before writing anything. These are file-copy and preservation checks. They do not establish that a model followed the workflow.

## Claude compatibility candidate

Tested in disposable local Git fixtures with Claude Code CLI **2.1.337** and a local bare Git remote. No customer project, account credentials or model calls were used.

| Check | Observed result |
|---|---|
| Adoption | The earlier Claude-only copy example was checked before consolidation. The shared copy block above supersedes it. |
| Claude discovery | `claude plugin validate --strict` accepted both installed directories. The init event and `/context all` identified the project entry, framework skills and optional reviewer. The command list contained both `code-review` and `workflow-code-review`. |
| Restricted reviewer | Starting the CLI with `--agent workflow-reviewer` and running the local `/context all` command advertised exactly Read, Grep and Glob. This exercised the selected agent as the main session. No delegated review took place. |
| No optional reviewer | Without the project agent definition, the startup event omitted `workflow-reviewer`, retained the bundled and project review skills and still listed built-in worker types. The native delegation tool was listed as `Task`. Starting with `--permission-mode plan` reported plan mode. |
| Worktree baseline | Two native `claude --worktree` sessions from the same dirty feature checkout started at different commits. The default matched the default branch and lacked the feature contract. Setting `worktree.baseRef` to `"head"` matched the feature commit and included the contract. Neither copied the dirty README or the new untracked file. |

**Not run in a signed-in model session:** actual subagent delegation and effective restrictions in that delegated context, skill execution, native plan acceptance/rejection, recovery after compaction and multi-worker integration. Run the [three-session acceptance check](tool-compatibility.md#three-session-acceptance-check) before claiming those behaviors. No live Codex or Gemini regression run was performed for the skill rename.

## Historical release checks for v1.7.0-rc.1

### Structural checks performed

- **Relative Markdown links:** 57 checked in this release package; no missing local targets. After the proposed three-step installation, 33 links inside the copied `.ai-workflow/` folders and 3 links inside installed skill folders resolved in a disposable Codex target.
- **Skill metadata:** The three `SKILL.md` files contain frontmatter with matching `name` and `description` fields; all refer to request validation.
- **Provider entry files:** Codex, Claude Code, and Gemini CLI instructions link to request validation and explain handoffs.
- **Mermaid graph static inspection:** Main workflow has 33 reachable nodes, 47 recognized edges. Orchestration subflow has 19 reachable nodes, 25 recognized edges. These numbers were checked with a lightweight graph scanner, **not a Mermaid parser**.
- **Manual-copy smoke test:** Copied the entire `framework/` and `docs/` directories into `.ai-workflow/`, all three skills into `.agents/skills/`, and the Codex entry file to the application root. Verified the resulting shared-policy, template, skill, and reference paths. An existing application README was preserved. Automatic merging into a pre-existing `AGENTS.md` was intentionally not attempted.
- **Archive:** ZIP created and integrity-checked; no corrupt entries detected.

### What these checks do not prove

- Mermaid syntax rendering in a Mermaid-capable editor, beyond simple graph reachability.
- Automatic discovery/activation of skills by a specific installed coding-agent version.
- Runtime evaluation of short tickets or inaccurate prompts, question quality, and whether the agent follows the correct step order.
- Real subagent spawning, independent workspaces, permissions, or failure recovery.
- Successful application builds/tests or improved delivery outcomes.

### Required next validation

1. Run `docs/workflow-scenario-tests.md` against a disposable sample project in the chosen provider, recording actual artifacts and observed behavior.
2. Check automatic and explicit skill activation, plus no activation for nonmatching requests.
3. Run a full-stack and blocked-environment case, then verify orchestration and G4 evidence are honest.
4. Inspect the actual Mermaid diagrams in the team's Mermaid editor; fix any parser/runtime incompatibility.

**Verdict:** Documentation **release candidate structurally checked**. **Runtime and product outcomes are not yet validated.**
