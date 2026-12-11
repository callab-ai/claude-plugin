---
name: callab-launch-readiness
description: Check whether a Callab agent is ready to go live, fix what blocks it, and publish it. Use when the user asks if an agent is ready, wants to publish or launch it, or before connecting it to a campaign or phone number.
---

1. Say you are running a fresh advisor scan, then `advisor_scan` with `scope: "agent"` and
   `object_id` set to the agent's id, so the checklist reflects the current
   configuration. Then `get_agent`: its view shows the launch checklist (`advisor_agent`
   with `agent_id` shows it too).
2. **Blocked** means a required check is failing; it cannot be published until fixed.
   Warnings publish anyway, but say what each risks.
3. For each failing or warning check, `advisor_findings` (`scope: "agent"`, `object_id`)
   gives the detail. Explain it in one line and propose the fix.
4. Fix with the user's agreement (`update_agent`, or `callab-build-agent` for prompt and
   knowledge work), then scan again and show the new checklist.
5. Finish with a test conversation (`text_call`; the user asking for a test is the
   go-ahead; still say what you will send) and a clear verdict: ready, ready with
   warnings, or blocked and why.
6. **Publish** only when it is ready and the user confirms. Say that publishing makes the
   current draft the live version that campaigns and deployments run unless they pin
   another one. Then `publish_agent` with `id`; pass `expected_version_id` only when the `get_agent`
   you just read shows a `head_version_id`, otherwise omit it. A `409 stale_version` means
   the agent changed since: read it again, show what changed, and ask before retrying.
