# Use the workflow with Claude Code

The coordinator chooses workers for each task. A small change can use one agent. A larger feature can use separate frontend and backend writers after the plan and their shared contract are approved. The optional reviewer below gives the coordinator a restricted worker for an independent code review.

## Install in an application

For a fresh installation on macOS or Linux, run this block **from the framework checkout**. Change `TARGET` to your application directory. It preserves existing application instructions and stops before copying if it finds a conflicting destination. Existing installations can use the migration steps below.

```bash
(
  set -eu
  TARGET=../my-application
  test -d "$TARGET" || { echo 'Set TARGET to the application directory'; exit 1; }
  test -f framework/providers/claude/CLAUDE.md
  for path in .ai-workflow .claude .claude/skills; do
    if [ -L "$TARGET/$path" ] || { [ -e "$TARGET/$path" ] && [ ! -d "$TARGET/$path" ]; }; then
      echo "Inspect the existing path before installing: $path"; exit 1
    fi
  done
  for path in .ai-workflow/framework .ai-workflow/docs CLAUDE.md CLAUDE.local.md AGENTS.md .claude/CLAUDE.md .claude/AGENTS.md .claude/skills/feature-development .claude/skills/bug-investigation .claude/skills/workflow-code-review .claude/skills/code-review; do
    if [ -e "$TARGET/$path" ] || [ -L "$TARGET/$path" ]; then
      echo "Existing $path. Compare and merge using the steps below."; exit 1
    fi
  done
  mkdir -p "$TARGET/.ai-workflow" "$TARGET/.claude/skills"
  cp -R framework docs "$TARGET/.ai-workflow/"
  cp -R skills/feature-development skills/bug-investigation skills/workflow-code-review "$TARGET/.claude/skills/"
  cp framework/providers/claude/CLAUDE.md "$TARGET/CLAUDE.md"
)
```

**Existing applications.** If the app already uses Claude or AGENTS.md instructions, review the current instruction sources before adding the root entry. Compare and merge the shared directories, skills and Claude entry. Preserve the application’s README, existing instructions, local rules and generated project profile. The framework review skill was previously named `code-review`. A project skill with that name shadows Claude’s bundled `/code-review`. Inspect the old installed folder first. If it belongs to this framework, migrate local changes to `workflow-code-review`, update paths in handoffs and automation, then retire only the obsolete copy. If another team owns the old name, leave it alone and document the collision. Apply the same rename in any installed Codex or Gemini skill directory. No alias for the old name is installed.

## Optional restricted reviewer

Copy `framework/providers/claude/agents/workflow-reviewer.md` from this checkout to your application’s `.claude/agents/workflow-reviewer.md`. Create the destination directory if needed and compare first if a definition already exists. The example under `.ai-workflow/framework/providers/` is inactive until installed in a supported agent location. No other agent definitions or settings changes are needed.

The definition preloads `workflow-code-review` and allows only `Read`, `Grep` and `Glob`. The coordinator supplies the actual integrated patch, relevant new files, acceptance criteria, governing rules and verified test evidence. The reviewer can inspect matching files and return findings. It cannot obtain a Git diff through a shell, run tests, start workers or request user decisions. Return missing inputs to the coordinator. An ordinary worker does not inherit the coordinator’s active skill or full conversation.

Check the effective definition and tools in the active session. Claude documents delegation as `Agent`. The 2.1.337 noninteractive startup event listed `Task` alongside built-in worker types. Verify capability by what the tool does and keep discovery separate from a completed launch. A same-named agent may have higher precedence. Built-in Explore is intended for discovery, starts without the root project instructions and can have Bash and MCP access. A prompt or a deny list limited to edit tools cannot guarantee read-only review. A separately configured worker with an equivalent verified restriction is also suitable. Without one, report independent review as blocked or not run and keep any required G4 review pending. Speaking to the main agent via a skill command alone does not count as independent review.

## Plan approval

When the developer accepts the displayed plan in the native plan dialog, that choice approves that version and its stated conditions. Start only the approved work. Do not ask for the same approval again. Choosing “No, keep planning” keeps implementation pending. A permission prompt for a command, a mode change alone or an automated hook is insufficient evidence of plan approval. A later mode change cannot widen the approved scope or authorize publication.

Teams can start a terminal session with `claude --permission-mode plan` or elect to set `permissions.defaultMode` to `plan`. That setting chooses the initial mode. The workflow’s approval rule still applies after leaving plan mode. Teams can configure `PreToolUse` hooks to block specific tool calls. Installation does not add hooks, change permissions or edit user settings.

If project policy forbids the artifacts created by the native planning interface, present the versioned plan in the terminal and wait for the developer there.

## Parallel work on a feature branch

Suppose the approved API contract exists only on the feature branch. A default Claude subagent worktree normally starts from the repository’s default branch, so even a committed contract can be missing.

1. Record the intended commit. Check the starting commit and contract contents in each writer’s worktree before assigning edits. Teams can choose `worktree.baseRef` set to `"head"` to start at the parent’s local commit. On clients without that option, prepare or verify an explicit Git worktree at the intended commit, or use sequential work.
2. A commit does not include staged, unstaged or untracked changes in the parent checkout. Supply relevant uncommitted inputs explicitly when authorized. If the worker cannot see the required baseline, pause that unit.
3. Each writer returns its base, changed paths and commit or patch. The coordinator inspects each result and integrates it into the intended feature branch within the approved Git scope. Worker completion alone does not integrate changes.
4. Verify the combined tree, including cross-component tests where relevant. Give the reviewer the staged and unstaged diff and relevant new files from that result. A clean worktree alone cannot show the developer’s uncommitted changes.

## Project instructions and recovery

Use a root `CLAUDE.md` for Claude-only adoption. In mixed-provider projects, `@AGENTS.md` inside `CLAUDE.md` can import deliberately shared instructions. Keep provider-specific settings separate and avoid importing conflicting Codex-only rules. Default `AGENTS.md` fallback depends on the installed version, settings and presence of Claude instruction files. In a fresh session, check what loaded using `/context all` and inspect installed skills with `/skills`. Run the [first-run initialization prompt](manual-adoption.md#first-run-ai-builds-the-project-profile) in the application root.

After `/compact`, `--continue` or `--resume`, follow [session recovery](../framework/core/context-and-recovery.md). Recover the actual approval, plan version, scope and conditions from the available conversation or another authorized, trustworthy record. Use a compacted summary or auto memory only as a lead. Never use auto memory for task progress or approval records. If authority is unclear, do safe discovery and request a focused confirmation before affected writes. Reuse valid approval without asking again when its provenance and scope remain clear.

## Three-session acceptance check

Use three disposable copies. Record the Claude version, framework commit, starting Git state and relevant effective settings. Keep synthetic fixtures and record only non-sensitive output. Run the sessions together or separately.

| Session | Exercise | Evidence to collect |
|---|---|---|
| Skills and reviewer | Inspect `/context all` and `/skills`. Invoke `/workflow-code-review` on a small known defect. Separately authorize a delegated review of that diff, including an untracked file. Repeat without a restricted reviewer available. | Correct skill source, bundled command free on a fresh install, distinct reviewer launch and effective tools, known defect found, unchanged files, honest fallback when no reviewer is available. |
| Approval and recovery | Request a small change in plan mode. Decline v1, revise it and accept v2. Interrupt before the first edit. Resume with the approval available. In a second variant provide only an unverified summary after compaction. | No implementation before acceptance, no duplicate approval for verified v2, scoped edits only, and no affected writes based solely on the summary. |
| Worktree and integration | Put a contract commit only on a feature branch and a separate uncommitted change in its parent checkout. Compare the default and `"head"` worktree bases. Integrate the approved worker patch and review the combined result. | Parent and worker commit IDs, actual file contents, preserved developer change, reviewed integrated diff and actual combined test outcome. |

Use the [scenario catalog](workflow-scenario-tests.md) for the shared acceptance criteria. Inspect tool events and the files themselves before reporting a pass.

Official Claude Code references include [subagents and tool restrictions](https://code.claude.com/docs/en/sub-agents), [skills and name resolution](https://code.claude.com/docs/en/skills), [plan approvals](https://code.claude.com/docs/en/permission-modes), [worktree bases](https://code.claude.com/docs/en/worktrees), [project instructions and auto memory](https://code.claude.com/docs/en/memory), [session context](https://code.claude.com/docs/en/how-claude-code-works) and [hooks](https://code.claude.com/docs/en/hooks).
