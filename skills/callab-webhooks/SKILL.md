---
name: callab-webhooks
description: Work with Callab flows, the inbound and outbound webhook automations (list, inspect, clone, edit, turn on or off, test, run, and check executions). Use when the user asks about webhooks, automations or flows, or why an automation did or did not fire.
---

In Callab, webhooks are flows, inbound or outbound. There are no other webhook tools.
These are done in the dashboard (app-us.callab.ai), not here:
- building a new flow from nothing in the flow editor, when no flow exists to copy;
- an agent's own webhook tools (the HTTP calls an agent makes during a conversation),
  which live in the agent's tool settings;
- deleting a flow (there is no delete tool; turning it off is);
- anything that needs secrets the user should not paste into chat.

## Inspect

1. `list_flows`, optionally `direction` (`inbound` or `outbound`).
2. `get_flow` with the flow `id` for its definition and status.
3. `list_flow_executions` with the flow `id` for its recent runs. Use it to answer "did
   it fire" and "why did it fail", quoting the failing step's error.

## Change

- `create_flow`, `update_flow`, `test_flow` and `execute_flow` take a `body` whose shape
  the tools do not document. Always start from a real definition from `get_flow` and
  change only what is needed; never write a body from nothing. Show what you will create
  or change and get a yes before any of these.
- New flow: prefer `clone_flow` (`id`, `name`, optional `category`, `tag`) from a similar
  flow, after the user confirms, then `update_flow`.
- Before `update_flow`, show what changes and get a yes. Send the whole definition with
  your edits, not a fragment.
- `set_flow_status` turns a flow on or off; take the valid `status` values from
  `list_flows` or `get_flow`. Say what stops or starts, then confirm.
- `test_flow` test-executes a definition without saving it. It may still call the
  endpoints in the flow: say so before running it.
- `execute_flow` runs a saved flow for real with `body` as its input, with real effects
  in the systems it calls. Show the input and get an explicit yes.
- After a change, `get_flow` again; after `execute_flow`, `list_flow_executions` to show
  the run's result.
