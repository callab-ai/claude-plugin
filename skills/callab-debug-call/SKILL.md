---
name: callab-debug-call
description: Explain why a specific Callab call failed or went wrong and what to change in the agent. Use when the user asks about a failed, short, dropped or bad call, a complaint, or why a particular call went the way it did.
---

1. **Find the call.** With an id, `get_call`. Otherwise `list_calls`, filtered by
   `agent_id`, `campaign_id`, `status` or `direction`, and confirm which one with the
   user if several match.
2. **Read it** from the `get_call` view: status, how it ended (`disconnectReason`),
   duration, quality score and reasoning, outcomes, and the full transcript.
   `get_call_outcomes` gives the extracted outcomes when the view shows none.
3. **Classify the failure**, citing the transcript turn:
   - never connected (busy, no answer, failed): telephony or the number, not the agent;
   - ended early by the caller: the opening line, latency or relevance;
   - ended by the agent too soon: an end-call rule in the prompt;
   - wrong or invented answer: missing knowledge, or the prompt allows guessing;
   - tool failure: the tool turn's text shows the error;
   - did the job, but the outcome was not captured: the post-call outcome definitions.
4. **Check the agent.** `get_agent` for its prompt and launch checklist. Quote the prompt
   line responsible when there is one.
5. **Recommend the smallest fix**, as a concrete edit (the line to change and its
   replacement). Offer to apply it with `update_agent` and to retest with `text_call`
   using the caller's words from the transcript.

Look at more than one call before calling something a pattern: `list_calls` for the same
agent and the same status.
