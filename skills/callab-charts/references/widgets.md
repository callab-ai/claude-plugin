# `query_data` widgets

`query_data` takes `widget` = `{ kind, data_source, spec }` (`version` defaults to 2, `id`
and `title` to placeholders) plus optional `from`, `to` and `campaign_id`. Results are
scoped to the caller's company. The examples below are the home dashboard's own widgets,
with labels removed; `query_stats` returns them in full.

## Kinds

| Kind | Answers | Spec keys |
|---|---|---|
| `stat` | one number | `stat` (`count`, `sum`, `avg`), `attribute` (`*` to count rows), `conditions`, `date_column`, optional `as: "duration"` |
| `line` | a trend over time | `series` (each `key`, `stat`, optional `attribute`, `conditions`), `time_bucket`, `conditions`, `date_column` |
| `bar` | values per category or time bucket | `breakdown_by` (`agent`, `campaign`, `time_bucket`), `series`, `limit`, `sort_by` `{ field, direction }`, `time_bucket` |
| `donut` | shares of a whole | `group_by` (a column), `stat`, `limit`, `conditions`, `date_column` |
| `radial` | a success percentage | `conditions`, `date_column`, `success_condition` |
| `summary` | several numbers at once | `metrics` (each `key`, `stat`, `data_source`, `conditions`, `date_column`; `rate` takes `rate_condition`) |
| `tabbed` | several charts in tabs | `tabs` (each `id`, `kind`, `spec`), shared `conditions`, `date_column` |
| `table` | rows | `breakdown_by`, `columns` (shape not documented: start from a dashboard widget) |

`spec.filters` takes `{ field, operator, value }` objects. `time_bucket` values seen in
the dashboard: `day`, `12hour`.

## `system:` conditions

Calls: `system:valid_call`, `system:ended_call`, `system:connected_call`,
`system:successful_call`, `system:failed_call`, `system:has_duration`.
Agents: `system:active_agent`. Campaigns: `system:active_campaign`.

## Examples

Total calls:
```json
{"kind":"stat","data_source":"campaign.calls","spec":{"stat":"count","attribute":"*","conditions":["system:valid_call"],"date_column":"started_at"}}
```

Total talk time (seconds):
```json
{"kind":"stat","data_source":"campaign.calls","spec":{"stat":"sum","attribute":"calls.call_duration","as":"duration","conditions":["system:valid_call"],"date_column":"started_at"}}
```

Calls, successful and failed per day:
```json
{"kind":"line","data_source":"campaign.calls","spec":{"conditions":["system:valid_call"],"date_column":"started_at","time_bucket":"day","series":[{"key":"calls","stat":"count"},{"key":"successful","stat":"count","conditions":["system:successful_call"]},{"key":"failed","stat":"count","conditions":["system:failed_call"]}]}}
```

Overall success rate:
```json
{"kind":"radial","data_source":"campaign.calls","spec":{"conditions":["system:valid_call"],"date_column":"started_at","success_condition":"system:successful_call"}}
```

Why calls end:
```json
{"kind":"donut","data_source":"campaign.calls","spec":{"conditions":["system:valid_call"],"date_column":"started_at","group_by":"disconnect_reason","stat":"count","limit":10}}
```

Successful and failed calls per agent (use `campaign` for per campaign):
```json
{"kind":"bar","data_source":"campaign.calls","spec":{"conditions":["system:valid_call"],"date_column":"started_at","breakdown_by":"agent","limit":10,"sort_by":{"field":"calls","direction":"DESC"},"series":[{"key":"callCount","stat":"count"},{"key":"successful","stat":"count","conditions":["system:successful_call"]},{"key":"failed","stat":"count","conditions":["system:failed_call"]}]}}
```

Average duration and answer rate:
```json
{"kind":"summary","data_source":"campaign.calls","spec":{"metrics":[{"key":"avg_duration","stat":"avg","attribute":"call_duration","as":"duration","data_source":"campaign.calls","conditions":["system:valid_call","system:ended_call"],"date_column":"started_at"},{"key":"answer_rate","stat":"rate","rate_condition":"system:connected_call","data_source":"campaign.calls","conditions":["system:valid_call"],"date_column":"started_at"}]}}
```

Active agents:
```json
{"kind":"stat","data_source":"campaign.ai_agents","spec":{"stat":"count","attribute":"*","conditions":["system:active_agent"]}}
```
