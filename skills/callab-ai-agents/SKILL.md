---
name: callab-ai-agents
description: Find, inspect and manage existing Callab voice agents (settings such as voice, language, opening line and who talks first, versions and rollback, cloning, saved test scenarios and runs). Use when the user asks to list or look up agents, change an existing agent's settings, roll one back, or run its test scenarios; prompt writing belongs to callab-build-agent and publishing to callab-launch-readiness.
---

Everything here goes through the Callab tools, never a browser or a dashboard login. To
design an agent from a job description use `callab-use-case-architect`; to create an agent
or write or rewrite a prompt use `callab-build-agent`; for a go-live check and publishing
use `callab-launch-readiness`.

## Find and inspect

1. `list_agents` with `search` (a name) and `status` when asked; `per_page` up to 100.
   The result carries a `total`. There is no modality filter: read `modality` on each row.
2. `get_agent` for one agent: its configuration, `head_version_id` and whether the draft
   has unpublished changes. `describe_agent` when the user wants every field.
3. Answer what was asked (name, status, language, voice, last change), not the record.

## Change settings

1. `get_agent` first. Take the field names and value formats from it and send the same
   keys back; never guess a key.
2. State the change in one line (field, current value, new value) and get a yes.
3. `update_agent` with `id` and only the changed fields. Anything beyond `name`,
   `modality`, `prompt_type` and `avatar_url` goes in `extra`: `prompt`,
   `begin_message` (opening line), `voice_id`, `language`, `who_talks_first`.
   - Voice: `list_voices` with `query` filters by name only. Read each voice's language
     and pick one that matches the agent's; say which and why.
4. `get_agent` again to confirm. The change is a draft until published.

Other actions, each after the user confirms:
- `clone_agent` copies an agent, optionally into another `workspace`.
- `migrate_agent_to_flow` creates a new flow agent from a prompt agent; the source stays.
- `list_skills` lists the skills the company can attach. No tool attaches one: point the
  user to the agent's settings in the dashboard (app-us.callab.ai).
- `delete_agent` is permanent. Only on an explicit request that names the agent, after
  asking whether a campaign, phone number or deployment still uses it.

## Versions and rollback

- Every `update_agent` creates a new revision. `list_agent_versions` shows the history.
- To undo a change: show the revisions, confirm which one, `rollback_agent` with `id` and
  `revision`, then `get_agent` to show the result. If it must go live, publish it through
  `callab-launch-readiness`.

Publishing is handled only by `callab-launch-readiness`, which checks the agent first.

## Test scenarios and runs

- Quick check: `text_call` with a realistic opening message (see `callab-build-agent`).
  The user asking for a test is the go-ahead; still say what you will send.
- Saved scenarios: `list_agent_scenarios` (`ai_agent_id`), `get_agent_scenario`.
- New scenario: `generate_agent_scenario` drafts one from the agent's configuration
  without saving it. Show it, adjust with the user, then `create_agent_scenario`
  (`ai_agent_id`, `name`, `steps`, `success_criteria`). Edit with
  `update_agent_scenario` (`id`, `body` with the changed fields) or rename with
  `rename_agent_scenario`.
- Run, after the user confirms which scenarios: `create_agent_eval_run` (`ai_agent_id`, `name`, `scenario_ids`), then
  `execute_agent_eval_run` (`run_id`, optional `max_turns`), then `get_agent_eval_run`
  for per-scenario results (check again if it is still running) and
  `analyze_agent_eval_run` for metrics and insights. Past runs: `list_agent_eval_runs`.
- Report pass or fail per scenario; for each failure, the turn where it went wrong and
  the prompt fix. Offer the fix, then run the same scenarios again.
- `delete_agent_scenario` and `delete_agent_eval_run` only when the user asks.
