# Did the agent run, or did it just get an ID?

I build [RunTally](https://github.com/benjiidelpech-ctrl/runtally-agents) to check Claude Code and Codex logs before retrying a task. Your files stay on your machine.

**[Check a session for free](https://runtally-agents.bdelpech.chatgpt.site/subagents?src=github)** · [Find a missing tool result](https://runtally-agents.bdelpech.chatgpt.site/missing-tool-results?src=github)

### Three launches, three different next steps

These three calls come from one [synthetic Codex session](https://github.com/benjiidelpech-ctrl/runtally-agents/blob/main/codex/parent.jsonl). Each call got a reply.

| Evidence | What I'd do next |
| --- | --- |
| [Lines 2–3](https://github.com/benjiidelpech-ctrl/runtally-agents/blob/main/codex/parent.jsonl#L2-L3) · The agent path already exists. | Check for an existing task before retrying. |
| [Lines 4–5](https://github.com/benjiidelpech-ctrl/runtally-agents/blob/main/codex/parent.jsonl#L4-L5) · The parent got an ID. The child log is missing. | Locate the child log. The ID alone can't tell us what ran. |
| [Child log](https://github.com/benjiidelpech-ctrl/runtally-agents/blob/main/codex/child.jsonl#L2-L3) · A command ran and returned exit code 1. | Inspect the failed assertion before launching another agent. |

### Reviewing a whole folder?

[Preview the eight-session report](https://runtally-agents.bdelpech.chatgpt.site/report?src=github) · **RunTally Agents Pro · US$9 once**

One folder scan groups launch errors, missing evidence and tool activity into a local HTML report. Includes a desktop VS Code extension and an optional Node.js CLI for one user. The missing-result checker is free and separate.
