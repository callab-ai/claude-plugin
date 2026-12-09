---
name: callab-charts
description: Chart or break down a Callab metric by a dimension or over time with query_stats and query_data (calls per day, success rate trend, calls by agent, campaign or end reason), as a chart card or table. Use when the user asks to chart, plot or graph a metric, or to break one down by agent, campaign, reason or period.
---

Both tools are read-only. Neither saves anything; there is no tool to create or change a
dashboard, so a chart the user wants to keep is added in the dashboard (app-us.callab.ai).

## Pick the tool

- `query_stats` runs an existing dashboard's widgets. No `slug` means the home dashboard;
  `campaign_id` scopes it to one campaign. Use it when the dashboard already answers.
- `query_data` dry-runs one widget you define. Use it for any other question.

## Dates

- `from` and `to` are `YYYY-MM-DD`, and `to` is inclusive: the whole day counts.
- Last 7 days: `from` = today minus 6 days, `to` = today. A month: its first and last
  day (November 2026 is `2026-11-01` to `2026-11-30`, not `2026-12-01`). One day: the
  same date for both.
- State the exact range in the answer.

## Build a `query_data` widget

1. Pick the `kind` for the question and copy the matching example from
   `references/widgets.md`: one number `stat`, a trend `line` or `bar`, shares `donut`,
   a success gauge `radial`, several numbers `summary`, rows `table`.
2. Set `data_source`: `campaign.calls`, `campaign.campaigns` or `campaign.ai_agents`.
3. Change as little as possible. Keep the `system:` conditions (`system:valid_call` and
   the others in the reference) so the numbers match the dashboard. `query_stats` returns
   every home widget's spec too: copying one of those is the safest start.
4. Field names are database columns in snake_case (`started_at`, `call_duration`,
   `disconnect_reason`), not the camelCase names some views show. If the tool rejects a
   field or key, tell the user what failed instead of guessing again and again.
5. Scope to one campaign with `campaign_id`. For one agent, break down by `agent` and
   read that agent's row.

## Present

- When the result shows as a chart card, add two or three lines: the range, the headline
  number or trend, and anything odd. Do not repeat every value.
- Otherwise give a compact table (time ascending, or categories largest first) and offer
  to draw it as a chart.
- An empty or zero result: check the range and the conditions before saying there was no
  activity.
- Durations come in seconds; convert to minutes for totals.
