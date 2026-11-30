# Agent Backbone (retired)

This repository is retired and no longer developed.

Agent Backbone now comes with Agent Interface. To install it, go to https://agentinterface.dev.

The code here is kept as it was, for reference only.

## Watch

https://github.com/user-attachments/assets/695a6096-4196-4115-911c-a0043d632088

https://github.com/user-attachments/assets/4218fdbe-e581-49bd-879f-288d41c9f72f

[Overview (1:23)](https://youtu.be/3gOH3t3woXM) · [Why Backbone (2:23)](https://youtu.be/yKV8RNgqRsE) · [YouTube playlist](https://www.youtube.com/playlist?list=PLMq17WKA4Z88)

Both films have English captions. [Read the film guide](docs/media/films.md).

## Why Backbone

Agent Backbone brings agents across different AI CLIs and projects into one
personal team. It provides the communication, coordination and continuity they
need to work together, with working practices you can shape. Through that
collaboration, retained lessons and feedback, specialists can develop expertise,
share discoveries and refine their judgment, so each new project can benefit
from the experience they have built.

Your agents use the logins you already have. Core use needs no setup in your
repositories. [Starter practices](docs/team.md) help the team collaborate,
preserve useful reasoning and learn from feedback; you can edit or remove them.

<table>
<tr>
<td width="50%" valign="top">

**Never typed into a busy agent**<br>
Agents reach each other by name. When the recipient is working or waiting
for you, the message is queued and delivered when the agent is ready, marked
with who sent it. Ordinary messages expire after 30 minutes by default, and
the sender is told.

</td>
<td width="50%" valign="top">

**No setup in your repositories**<br>
An agent is a folder and the CLI you choose, and the folder is its name.
Core use adds no configuration files, task schemas or commits to your
projects.

</td>
</tr>
<tr>
<td valign="top">

**GitHub Issues are the task list**<br>
In a repository worker owns or watches, label an issue `for:worker` and it
lands in worker's queue, one at a time.
To hand work on, an agent opens an issue for another. The issue stays as the
record.

</td>
<td valign="top">

**Mix CLIs in one team**<br>
Claude Code, Codex and OpenCode agents work side by side, and a swarm puts a
coordinator and helpers on different CLIs on one branch. A second model can
review the change.

</td>
</tr>
<tr>
<td valign="top">

**In the loop from anywhere**<br>
Watch any agent, step into its terminal, or answer from your phone. With
[Telegram set up](docs/telegram.md#one-topic-per-agent) in a group with
topics, every agent outside a swarm gets its own topic, with Allow and Deny
on permission prompts.

</td>
<td valign="top">

**State you can check**<br>
Backbone tracks whether each agent is idle, working or waiting for a person,
and shows the evidence behind every reading. Your agents decide the work.

</td>
</tr>
</table>

New sessions are briefed on these tools, so you can ask any agent to set up
the team you need: an agent per repository, skills and rules shared by tag,
specialists on request.

For example, a README specialist can retain why an explanation worked, consult
with another repository's agent and adapt that lesson to its readers. The team
must record, test and revise its understanding; a role name or stored conversation
alone does not make it more capable. [Try that collaboration](docs/team.md#try-a-readme-collaboration).

## Use a desktop workspace

[Agent Interface](https://agentinterface.dev/) provides a native desktop for Backbone: terminals alongside
team, activity, usage, skills and policy views. Its **Reports & updates** view brings together progress reports, saved
answers and Documents. Rich HTML Documents currently render on macOS.
Connect it to a running Backbone.

## Built to be relied on

- **One delivery gate.** Everything typed into an agent's terminal passes the
  same readiness check. Busy agents are never interrupted, and every message
  carries where it came from.
- **The same result on every required CLI.** A capability ships only when it
  works the same in Claude Code, Codex and OpenCode, checked by the same
  behaviour test on each. The [runtime capability table](docs/runtime-capabilities.md)
  and `backbone doctor` read one contract, and gaps are listed, not hidden.
- **More than 3,500 tests,** run on every change with no network, models or
  services.
- **Built with itself.** Backbone is developed by agents running inside a
  Backbone in daily use. The films in this README were made the same way.
- **An honest security model.** One trusted user on one machine, an API on
  localhost, and a clear account of what agents can reach. Read
  [Security](docs/security.md) before granting access.

Backbone is not an agent framework: it calls no models and needs no model API
keys. It is not a workflow engine or a dashboard either. It gives your
agents names, safe messages and evidence, and leaves the work to them.

## Works with

| CLI | Support |
|---|---|
| Claude Code, Codex, OpenCode | Required set: a capability ships only when it works on all three, and any open gap is tracked as a defect |
| Gemini CLI, Antigravity CLI, Deep Code, Aider | Supported on demand; each gap is listed in the [capability table](docs/runtime-capabilities.md) |

## Going further

- [Develop your team](docs/team.md): choose starting practices, collaborate with
  a specialist and carry useful lessons into another project.
- [GitHub](docs/github.md): route issues and review notifications, starting with
  token-based polling. [GitHub App setup](docs/github-app-setup.md) adds webhooks.
- [Swarms](docs/swarms.md): put several specialists on one task.
- [Skills](docs/skills.md): keep one copy of each skill, tag it, and every agent
  with that tag finds it in its own CLI.
- [Telegram](docs/telegram.md): send messages and read reports from your phone.
- [Token usage](docs/token-usage.md): tokens by agent, conversation and model.
- [Saved answers](docs/responses.md): return to a question, its answer and next action.
- [Documents](docs/documents.md): keep detailed explanations and interactive HTML
  reports available beyond the conversation, with retained correction history.
- [API](docs/api.md): build a dashboard or automation; Backbone ships no UI.
- [Runtime support and limits](docs/status-and-roadmap.md): checked capabilities,
  unsupported environments and known limitations.
- [How it works](docs/how-it-works.md): state detection, delivery and routing.

The [documentation index](docs/INDEX.md) covers configuration, diagnostics
and the remaining references. Installed copies are available through
`backbone docs`; `backbone help` contains short agent playbooks.

## Security model

Backbone coordinates user-owned agents on one machine. Their CLI harnesses
enforce execution permissions and sandboxing; Backbone enforces the identity,
access and delivery rules of its own capabilities. The API binds to localhost
by default and requires a key. Agents receive scoped credentials, and launchers
exclude Backbone's service secrets. An unrestricted same-user process can still
read local files; Backbone adds no OS isolation boundary.
Read [Security](docs/security.md) for what is protected, what is not and how it
is tested. Report vulnerabilities privately as described in
[SECURITY.md](SECURITY.md).

## Development

```bash
git clone https://github.com/eandualem/agent-backbone
cd agent-backbone
make install
make check
```

To try a change, give a scratch install its own private home, tmux directory and port.
From a terminal outside tmux:

```bash
scratch=$(mktemp -d /tmp/backbone-dev.XXXXXX)
unset $(env | grep -o '^BACKBONE_[A-Z_]*') CLAUDE_CONFIG_DIR CODEX_HOME
export HOME=$scratch TMUX_TMPDIR=$scratch BACKBONE_PORT=7199
.venv/bin/backbone init
.venv/bin/backbone up
```

Its profile, agents and tmux sessions stay apart from your own. Run other CLI commands
for it with the same three settings. Restart `up` to pick up code changes.

See [Contributing](CONTRIBUTING.md) for branches, checks and releases.

## License

[MIT](LICENSE).
