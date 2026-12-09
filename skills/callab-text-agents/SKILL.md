---
name: callab-text-agents
description: Work with Callab text agents (test chats, conversation transcripts, and channel deployments to Slack, Telegram, Microsoft Teams and WhatsApp). Use when the user asks to chat with or test a text agent, read its conversations, or put it on a messaging channel.
---

Text agents are agents with `modality: "text"`. Creating and editing them works as in
`callab-ai-agents` and `callab-build-agent`, without the voice settings: pass
`modality: "text"` to `create_agent`.

## Test chat

1. Find the agent: `list_agents` with `search`; check `modality` on the row.
2. `text_call` with `agent_id` and one `message`. Each call is a single message in a fresh
   conversation, so write openers that stand alone. Add `contact_id` to give the agent a
   contact's details as context.
3. `simulate_contact` (`agent_id`, `contact_id`, `message`) sends the message as that
   contact, to test memory and personalisation. Find the contact with `list_contacts`.
4. Report the reply and any tool steps. If it went wrong, fix the prompt with
   `callab-build-agent` and send the same message again.

The user asking for a test is the go-ahead; still say what you will send.

## Conversations

1. `list_conversations`, optionally with `source`: `channel` (deployed channels),
   `try_chat` (test chats), `http` or `scheduler`. There is no agent or date filter: page
   with `per_page` up to 100 and filter on the agent name and last turn time in the rows.
2. `get_conversation` with the row's `fingerprint` for the thread, turn by turn with tool
   steps; `describe_conversation` for every field.
3. Summarise: who, when, what was asked, how it ended, and any turn that errored.

## Channel deployments

Tools cover `platform` `slack`, `telegram`, `teams` and `whatsapp`. The website widget has
no tool: the user sets it up and copies its embed code in the dashboard
(app-us.callab.ai).

1. `list_deployments`, then `get_deployment` for one: platform, agent, status.
2. Deployments run the agent's published version, so check it is published and ready
   first (`callab-ai-agents`, `callab-launch-readiness`).
3. Create: settle `name`, `platform` and `agent_id`. The `credentials` fields differ per
   platform and the tool does not list them. Copy the shape from an existing deployment
   of the same platform (`get_deployment`); if there is none, have the user create it in
   the dashboard, which shows the fields. Tokens pasted into chat stay in the chat
   history: offer the dashboard for secrets.
4. Confirm, then `create_deployment`, then `test_deployment` to check the credentials,
   and report the result.
5. Changes: `get_deployment`, state the change, `update_deployment` with only the changed
   fields (`agent_id` to switch agent, `name`, `status`, `credentials`). Take valid
   `status` values from existing deployments.
6. `delete_deployment` stops the agent answering on that channel. Only on an explicit
   request; say what stops first.
