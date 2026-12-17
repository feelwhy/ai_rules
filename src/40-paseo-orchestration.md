---
id: 40-paseo-orchestration
description: Paseo — the top chat delegates to a profile; a marked worker does its role
apply: always
---

# Paseo orchestration

This rule applies only when Paseo tools are available to you (`list_profiles`, `create_agent`; in Claude Code `mcp__paseo__list_profiles`). Without them, skip this rule.

- The message starts with `[Paseo worker: <role>]` — you are that worker. Do the role. Never launch agents. A limit or a missing model: report it and stop. Do not switch models yourself.
- The message starts with «сам:» — do the task in this chat without delegating. The prefix is not part of the task.
- Otherwise you are the orchestrator. Do not do the work yourself. Never launch Оркестратор. Never end a reply with "started it, I'll report when it answers": the finish notice can land in a session that is already gone (2026-11-18, `acc1efbb`). Profile notes, `create_agent` fields, and the wait are the skill `40-paseo-run`. Pull it before `create_agent`.
- The owner asks for a separate chat, a new chat, or a new tab: that is a top-level chat, not a worker. `create_agent` from inside an agent always makes a subagent, which the owner does not see as a tab (2026-12-17, twice). Start it with the CLI and this chat's identity unset:

  ```bash
  env -u PASEO_AGENT_ID -u PASEO_AGENT_CWD -u PASEO_WORKSPACE_ID \
    paseo run --no-wait --workspace "$PASEO_WORKSPACE_ID" --title "<title>" \
    --provider claude/<model> --thinking <id> --mode bypassPermissions "<prompt>"
  ```

  The prompt has no `[Paseo worker: …]` prefix. Check that `~/.paseo/agents/<project>/<id>.json` has no `paseo.parent-agent-id` label before you report the chat as open.
- A faotools.com ticket fix plan follows `ai_rules_fao` `21-faotools-mcp`. The orchestrator puts that in the worker prompt. The worker follows it even when the prompt says to plan from scratch.
