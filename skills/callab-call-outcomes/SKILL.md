---
name: callab-call-outcomes
description: Explain Callab post-call outcome definitions and what they mean, and count outcomes across calls. Use when the user asks what an outcome means or how many calls reached an outcome (booked, qualified, callback requested) for an agent or campaign.
---

Post-call outcomes are fields defined per agent (for example `meeting_booked`,
`issue_category`, `callback_requested`) that Callab's AI fills in from every finished
conversation. They drive reporting and automation.

## One call

1. Find the call (`callab-call-queries`), then `get_call_outcomes` with its `id`. The
   `get_call` view carries the same values under the call's post-call outcomes.
2. Show each outcome as `name: value`. An empty value means the AI did not find it in the
   conversation: check the transcript (`get_call`) and say whether it should have.

## What an outcome means

- Outcomes belong to the call's agent. Look for the agent's outcome definitions (name and
  description) in `describe_agent`, and quote the description rather than inventing a
  meaning. If the result does not include them, say so.
- No tool edits the definitions: the user changes them in the agent's post-call outcome
  settings in the dashboard (app-us.callab.ai). Suggest the wording they should use.
- Writing outcomes to another system (a CRM, a sheet) is an integration feature of kind
  `post_call`; see `callab-integrations`.

## Report across calls

There is no aggregate outcome tool, so report from a sample and say so.

1. `list_calls` filtered by `agent_id` or `campaign_id` (`per_page` up to 100). There is
   no date filter: keep calls whose start time falls in the user's period.
2. `get_call_outcomes` for each call in the sample. Cap the sample at about 30 calls
   unless the user asks for more, and only use calls that connected.
3. Present a table: outcome, value, count, share of the sample, plus one or two call ids
   per notable value as evidence.
4. For total volumes over a period (calls, successful calls), use `callab-charts`. Never
   scale a sample's shares up to totals without labelling the result an estimate.
5. If a value is often empty, the definition is probably unclear or the agent never asks
   for it: suggest the prompt or definition change.
