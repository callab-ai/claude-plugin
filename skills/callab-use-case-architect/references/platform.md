# What Callab can do (for specifying agents)

**Agents** are voice or text, with a single prompt (`mono`) or a state-machine `flow`
(nodes, edges, extracted variables). Settings: language, begin message and who speaks
first, LLM model, voice and speed, interruption sensitivity, max silence, background
audio, denoiser, turn detection, answering-machine detection, max call duration, data
retention and PII redaction.

**Agent-callable tool types**: webhook, send_email, knowledge_base,
calcom_check_availability, calcom_book_meeting, schedule_task, memory, ask_user_form.
Every feature of a connected integration also becomes a callable tool.

**Knowledge bases**: text, URL, uploaded file, Google Doc, JSON, Excel/CSV; attached per
agent and queried mid-conversation; they carry eval sets and runs.

**Integrations**: HubSpot, Salesforce, Zoho CRM, Pipedrive, GoHighLevel, Zendesk,
ServiceNow, Genesys, Amazon Connect, Google Sheets, Cal.com, Twilio. Each exposes
features of four kinds: sync, ai_tool (callable mid-conversation), post_call, manual.

**Campaigns**: inbound or outbound, one agent (optionally pinned to a version). Outbound
selects contacts by source, tag or category and maps per-contact variables into the
prompt. Calling window (days, from/to, time zone), retries and delays. One phone number
serves at most one inbound and one outbound campaign at a time.

**Post-call outcomes**: per-agent fields extracted from every finished conversation
(intent, qualification, resolution, callback requested…), driving reporting and
automation.

**Contacts**: tags, categories, sources, custom metadata, CSV import, per-contact memory
the agent recalls on later calls.

**Phone numbers**: bought from Twilio, or bring-your-own SIP (Ziwo, Maqsam, GoAutoDial,
or any trunk).

**Text deployments**: Slack, Telegram, Microsoft Teams, WhatsApp, an embeddable widget.

**Escalation**: transfer to a human through the agent console's queues.

**Test and release**: test chat and calls, eval suites, the Advisor, the launch checklist
that gates publishing, versions with diff and rollback.

**Not Callab**: a CRM, a ticketing system, a payment processor, a data warehouse. When a
use case needs one, use a connected integration if one exists, else a stub tool naming
the system. Never invent a platform capability.
