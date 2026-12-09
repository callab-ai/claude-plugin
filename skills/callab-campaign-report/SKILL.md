---
name: callab-campaign-report
description: Report how a Callab campaign is performing (progress, volume, connection, outcomes, failures) and what to change. Use when the user asks how a campaign is going, for campaign results or performance, or to compare campaigns.
---

1. **Find the campaign**: `list_campaigns` (search by name), then `get_campaign`, which
   shows its status, schedule, agent and recent calls.
2. **Get the numbers**: `query_stats` with `campaign_id` (and `from`/`to` when the user
   names a period) runs the campaign dashboard's widgets. `get_campaign_stats` gives
   company-wide campaign totals for comparison.
3. **Sample the calls**: `list_calls` with `campaign_id`, a page or two, and open two or
   three representative ones (a success, a failure, a short one) with `get_call`.
4. **Report** in this order, short:
   - headline: calls placed, connected, average duration, the outcome that matters;
   - what is working, with one call as evidence;
   - what is not, with the cause (telephony, timing window, opening line, agent prompt);
   - two or three changes, most impactful first.
5. Offer the changes: agent edits through `callab-build-agent`; schedule or retry changes
   with `update_campaign`; `pause_campaign` / `resume_campaign` only when the user asks.
