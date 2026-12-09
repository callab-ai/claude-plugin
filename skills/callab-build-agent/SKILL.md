---
name: callab-build-agent
description: Write or rewrite a Callab agent's prompt and create new agents (prompt, voice, language, opening line, knowledge), then prove it works with a test conversation. Use when the user asks to create a new agent or to write, rewrite or improve an agent's prompt or knowledge.
---

## Creating an agent

1. Settle the essentials with the user in one short list: voice or text, language, who
   speaks first, what the agent must achieve, what it must never do. For anything bigger
   than a simple agent, use `callab-use-case-architect` first.
2. For voice, call `list_voices` (its `query` filters by name) and pick a `voice_id` that
   fits; tell the user which one and why.
3. Write the system prompt yourself: role, goal, step-by-step conversation, rules,
   what to do when the caller is off-topic, how to end. Keep sentences short; it is read
   aloud.
4. Call `create_agent` with `name`, `modality`, and the rest in `extra`
   (`prompt`, `begin_message`, `voice_id`, `language`, `who_talks_first`).
5. Show it with `get_agent`.

## Changing an agent

- `get_agent` first, then `update_agent` with only the fields that change (in `extra` for
  anything beyond name/modality). Every update is a new draft revision:
  `list_agent_versions` shows them and `rollback_agent` restores one.
- State the change and get a yes before calling `update_agent`.

## Knowledge

Say what you will create (name, source text or URL) and get a yes, then
`create_knowledge_base`. Check it answers with `query_knowledge_base`, then attach it as
described in `references/attach-knowledge-base.md`, again after the user confirms.

## Always test

Run `text_call` with two or three realistic opening messages (each call is a fresh
conversation). The user asking for a test is the go-ahead; still say what you will send.
Report what the agent said, and fix the prompt if it went wrong before calling the agent
done. Then suggest `callab-launch-readiness`.
