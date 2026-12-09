---
name: callab-campaigns
description: Create and manage Callab campaigns (agent, inbound or outbound, schedule, contacts, pause, resume, archive). Use when the user wants to set up a campaign, change its schedule, contacts or agent, or start, pause or resume calling.
---

An outbound campaign calls real people. Starting it, resuming it, or setting its `status`
to `scheduled` or `running` needs the user's explicit go-ahead after you spell out the
agent, the contacts, the days, the hours and the time zone.

## Find and inspect

1. `list_campaigns` with `search` and `status` when asked; the result carries a `total`.
2. `get_campaign` for one: status, type, agent, time zone and progress counts (queued,
   done, no answer, busy, failed). `describe_campaign` shows every stored field; look there
   for the calling hours, retries and contact selection.

## Create

1. Settle with the user, as one short list: name, `type` (`outbound` or `inbound`), the
   agent (`list_agents`), `days` (0 to 6, 0 is Sunday), `timezone` (IANA, for example
   `Europe/Paris`; default UTC), calling hours, retries and, for outbound, which
   contacts. Do not collect a phone number: `create_campaign` and `update_campaign` have
   no phone number parameter, so the user assigns the number in the dashboard
   (app-us.callab.ai).
2. The campaign runs the agent's published version: check it with `advisor_agent` and use
   `callab-launch-readiness` if it is blocked.
3. Calling hours, retry policy and contact selection go in `extra`, whose keys the tool
   does not list. Best: after the user confirms, `clone_campaign` a similar campaign and
   `update_campaign` the differences. Otherwise copy the keys from `describe_campaign` on
   an existing campaign. With nothing to copy from, create the draft here and let the user set those parts in
   the dashboard (app-us.callab.ai). Never guess a key.
4. Contacts: `list_contacts` (`search`) to show who would be called. Selection by tag,
   category or source goes in `extra` as above.
5. Show the summary, get a yes, then `create_campaign` with `status: "draft"` (the
   default). Say you are running a fresh advisor scan, then `advisor_scan` and
   `advisor_findings` with `scope: "campaign"` and the campaign id; fix what they report.
6. Tell the user to assign the phone number in the dashboard before starting.
7. Start only when the user says so: `update_campaign` with `status` `scheduled` or
   `running`.

## Change

- `get_campaign` first, state the change and get a yes, then `update_campaign` with only the changed
  fields (`days`, `timezone`, `agent_id`, `name`, `notes`, `status`, or `extra`).
- Changing the agent of a running campaign changes who talks to the next people called:
  confirm it explicitly.
- `pause_campaign` stops calling and `resume_campaign` restarts it. Only when asked; say
  the effect before doing it.
- `archive_campaign` takes it out of use. Treat it as permanent: explicit confirmation
  that names the campaign.
- `clone_campaign` copies a campaign as a starting point, after the user confirms.

For progress, results and performance, use `callab-campaign-report`.
