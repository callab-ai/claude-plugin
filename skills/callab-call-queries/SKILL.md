---
name: callab-call-queries
description: Find, list or open Callab calls, filtering by agent, campaign, status, direction or search term and narrowing by date from the rows, and read a call's transcript, recording and scores. Use when the user asks to find, list or open calls, or what was said on a call.
---

## Find calls

1. Turn names into ids: `list_agents` or `list_campaigns` with `search`.
2. `list_calls` with any of `agent_id`, `campaign_id`, `direction` (`inbound` or
   `outbound`), `status`, `search` (a search term); `per_page` up to 100,
   `page` for more. The result carries a `total`.
   - Status: take the values from the calls' status field in an unfiltered page; do not
     guess them.
   - Rows show direction as `incoming` / `outgoing`; the filter still takes `inbound` /
     `outbound`.
   - Date: there is no date filter. Keep the rows whose start time is in range, and look at
     the order on the first page to know when to stop paging.
   - For counts per day, status or agent, use `callab-charts` instead of paging calls.
3. Show a short table: start time, direction, number, agent, status, duration, id. Offer
   to open one.

## Open a call

- `get_call` with `id` returns the call with its agent, campaign and contact: status, why
  it ended (disconnect reason), duration in seconds, quality score and its reasoning,
  sentiment, topic, outcomes, the transcript and the recording URL when there is one.
  `describe_call` shows every field.
- There is no separate transcript or recording tool; both come from the call view. No
  recording usually means the call never connected or recording is off; say which you see.
- Quote transcript turns as `Agent:` / `Caller:` with their words; summarise long calls
  and quote only the turns that matter. Tool turns show what the agent called.
- `get_call_outcomes` when the view shows no outcomes (`callab-call-outcomes`).
- For why a call failed or went badly, use `callab-debug-call`.

## Placing a call

`dial` places a real outbound call to `call_to` (E.164) bridged to the operator's console,
with no AI agent on it. Use it only when the user asks to call a number themselves.
Confirm the number and the caller id first (`phone_number_id` from `list_phone_numbers`,
or let the backend pick). It cannot test an agent: for that use `text_call`
(`callab-ai-agents`) or a campaign (`callab-campaigns`).
