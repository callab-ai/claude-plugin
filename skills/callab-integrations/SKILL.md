---
name: callab-integrations
description: Show which systems Callab integrates with, what each integration feature does, and which integrations the workspace has connected or should disconnect. Use when the user asks what Callab connects to, whether a CRM, helpdesk or calendar is connected, or what an integration can do for an agent.
---

Connecting an integration (sign-in or API keys) and testing a connection have no tool.
The user does both in the dashboard (app-us.callab.ai, Integrations). Never ask for
integration credentials in chat and never open a browser for them.

1. **What is available**: `list_integration_systems`. Answer with the names; keep each
   system's slug for the next step.
2. **What a system can do**: `list_integration_features` with `system_slug`. Group the
   features by kind:
   - `ai_tool`: a tool the agent can call mid-conversation (look up a record, book, create
     a ticket);
   - `post_call`: runs after a call ends, for example writing outcomes back;
   - `sync`: keeps data in step between Callab and the system;
   - `manual`: run on demand by a user.
   Explain each feature with its own description from the result; do not invent behaviour.
3. **What is connected**: `list_connected_integrations`, then `get_connected_integration`
   for one when the user wants its details.
4. **Using it in an agent**: a connected integration's `ai_tool` features become tools an
   agent can call. `get_agent` shows an agent's current tools. Attaching a feature to an
   agent is done in the agent's tool settings in the dashboard.
5. **Not connected yet**: say what connecting would unlock (from step 2) and where to
   connect it in the dashboard.
6. **Disconnect**: `disconnect_integration` only on an explicit request that names the
   integration. First say what stops: agent tools from it, syncs and post-call
   write-backs. Reconnecting needs the dashboard and the credentials again.
