---
name: callab-dashboard
description: Give the headline numbers for a Callab workspace (calls, success rate, minutes, agents, campaigns, billing balance) and what needs attention. Use when the user asks "how are we doing", for an overview or the headline numbers, or about their usage and balance.
---

All tools here are read-only; run them in parallel. Leave `workspace` unset (the user's
default workspace) unless the user names another.

1. **Period.** Default to the last 7 days including today: `from` = today minus 6 days,
   `to` = today (`to` is inclusive). Use the user's period when given.
2. **Collect.**
   - `query_stats` with `from` / `to` and no `slug`: the home dashboard. Its widgets
     include total calls, total call duration, active agents, active campaigns, overall
     success rate, a call summary (average duration, answer rate), calls and success
     rate over time, performance by agent and by campaign, and why calls end.
   - `query_stats` again for the previous period of the same length, for the trend.
   - `get_billing_balance`: credit, minutes used and left, messages left, expiry.
   - `advisor_workspace`: health findings by scope.
   - Only when asked: `get_campaign_stats` (campaign totals), `get_billing_plan`,
     `get_billing_subscription`, `get_billing_overview`, `list_billing_history`;
     `whoami` and `get_my_company` for which account this is.
3. **Answer** in this order, short:
   - four to six headline numbers, each with its change against the previous period;
   - what needs attention: advisor findings, low balance or near expiry, an agent or
     campaign with a poor success rate or many failed calls;
   - one or two next steps, naming the skill: `callab-debug-call`,
     `callab-campaign-report`, `callab-launch-readiness`, `callab-charts`.
4. Use the dashboard's own numbers; do not recompute them from call samples. When a
   number is missing or zero, say so and check the period before calling it a drop.
5. For an agent or campaign count beyond the widgets, use the `total` that
   `list_agents` or `list_campaigns` returns.
