# Getting started

This repository is retired and no longer developed. Agent Backbone now comes
with Agent Interface. To install it, go to https://agentinterface.dev.

## Requirements

- macOS or Linux, Python 3.11+, `tmux`
- At least one agent CLI on your `PATH`: `claude`, `codex`, `gemini`,
  `agy` (runtime `antigravity`), `opencode`, `deepcode`, `aider`. Sign in through that CLI before starting it
  here. See [runtime capabilities](runtime-capabilities.md) for what works on each.

## State hooks — nothing to install

With hooks, the runtime tells the backbone the moment the agent becomes
busy, idle, or waits for a person (plan approval, permission prompt,
question). Without them the backbone reads the terminal, which works but
is less precise.

Every session the backbone starts gets the hooks automatically, wired for
that launch only — no repository and none of the CLI's own configuration
is touched:

| Runtime | How the hooks reach the session |
|---|---|
| Claude Code | `--settings <data_dir>/hooks/claude-settings.json`; an unattended launch gets `claude-settings-unattended.json`, which also carries the one-time bypass consent |
| Codex | `-c hooks.<Event>=…` overrides, with the hook-trust prompt bypassed for the backbone's own hooks |
| Gemini CLI | `GEMINI_CLI_SYSTEM_SETTINGS_PATH=<data_dir>/hooks/gemini-settings.json` |
| OpenCode | `OPENCODE_CONFIG_CONTENT` loading the `opencode_hook.js` plugin |

The files under `<data_dir>/hooks/` are the backbone's and are regenerated
on every start. Deep Code, Aider and `shell` are read from the terminal.

For OpenCode, an agent's existing `OPENCODE_CONFIG_CONTENT` is preserved:
the backbone appends its hook to the plugin array without replacing provider
settings or permission rules. If the inline configuration cannot be merged as
a JSON object (for example, JSONC), the backbone logs a warning, leaves it
unchanged and falls back to terminal state detection. JSONC configuration files
remain managed by OpenCode itself.

For sessions you start *outside* the backbone, an optional one-time install
adds the same hooks to the CLI's own settings:

```bash
backbone hooks install claude                    # ~/.claude/settings.json
backbone hooks install claude --dir ~/code/app   # or one project
backbone hooks install codex                     # ~/.codex/hooks.json (then accept them once with /hooks)
backbone hooks install gemini                    # ~/.gemini/settings.json
```

## Codex permissions and scrolling

The backbone grants Codex access to Git commit data: objects, refs, logs,
the index, and commit bookkeeping files and locks. For linked worktrees, it
validates Git's reciprocal pointers before opening shared and private commit
paths. Codex normally protects `.git` even inside a writable checkout; these grants let
ordinary `git add` and `git commit` run inside the sandbox. On Linux, Codex's
sandbox accepts only directories, so the backbone opens just `objects`, `refs`
and `logs` there; `git add` and `git commit` still fail inside the sandbox on
Linux, because Git creates its lock files directly in the Git directory. Source files,
configured tooling directories (`agents.writable_dirs`) and the network are
also available. Git hooks and configuration, `.codex`, `.agents`, and unrelated
directories keep their existing protection. A `.git` symlink or unverified
worktree pointer receives no automatic Git grant. Directory resolution errors
(including symlink loops) also yield no automatic grant. See [Codex's protected paths](https://learn.chatgpt.com/docs/agent-approvals-security#protected-paths-in-writable-roots).

To have Codex review remaining permission requests automatically:

```bash
backbone config set agents.auto_review true
```

This selects Codex's `--approve-for-me` mode with its workspace sandbox.
Requests needing extra permission go to Codex's reviewer, which can approve
routine actions or refuse them. It does not guarantee every request will
run. Set the setting to `false` to use your own Codex approval configuration.
Unattended agents keep their no-prompt policy; other runtimes are unaffected.
The change applies on the next start or resume, including for an existing
conversation. See [automatic approval reviews](https://learn.chatgpt.com/docs/agent-approvals-security#automatic-approval-reviews).

Codex launches in inline mode (`--no-alt-screen`) with tmux mouse handling
enabled for its session. The wheel scrolls terminal history instead of
recalling earlier prompts. Press `q` to leave tmux copy mode and return to
input. Backbone preserves copy mode while you read or select text; incoming
messages wait until you leave it, including priority messages. Mouse selection
and explicit clipboard shortcuts are controlled by your terminal or workspace
viewer. Other runtimes retain your tmux mouse setting. For an already running
Codex session, enable mouse handling with
`tmux set-option -t '=NAME:' mouse on` (replace `NAME` with the agent name).

## Where things are

| What | Where |
|---|---|
| Secrets | `<data_dir>/.env` — `backbone secrets path` prints it, `backbone secrets set KEY` edits it |
| Settings, agents, events, deliveries | `<data_dir>/backbone.db` |
| Agent state from hooks | `<data_dir>/state/<agent>.json`, `<data_dir>/state/actions.jsonl` |
| Installed hook script | `<data_dir>/hooks/claude_hook.py` |
| API docs | `http://127.0.0.1:7120/docs` while running |
