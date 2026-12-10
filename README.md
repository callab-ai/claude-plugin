# Callab AI

Callab AI lets you build, test, run and analyse your Callab voice and text AI agents from Claude. Connect your Callab account and ask in plain language: list and inspect your agents, write or improve an agent's prompt, run a test conversation, check whether an agent is ready to launch, review calls, transcripts and outcomes, find out why a call failed, manage campaigns, integrations and webhooks, and chart your numbers.

## Setup

1. You need a Callab account at https://app-us.callab.ai.
2. Install the plugin, then open its **Connectors** section and connect **callab**.
3. Sign in with your Callab account and approve access. Claude then acts with your own Callab permissions.

The connector is the Callab MCP server at `https://plugin-us.callab.ai/mcp` (OAuth 2.1, no API keys).

## Skills

| Skill | Use it to |
|---|---|
| callab-ai-agents | Find, inspect and manage existing voice agents (settings, versions, test scenarios) |
| callab-build-agent | Write or rewrite an agent's prompt and create new agents |
| callab-text-agents | Test text agents, read their conversations, and manage channel deployments (Slack, Telegram, Microsoft Teams, WhatsApp) |
| callab-launch-readiness | Check if an agent is ready, fix blockers, publish it |
| callab-use-case-architect | Turn what an agent should do into a buildable use-case document saved to your workspace |
| callab-call-queries | Find, list or open calls |
| callab-call-outcomes | Outcome definitions, counts and meanings across calls |
| callab-debug-call | Find out why a specific call failed or went wrong |
| callab-campaigns | Create and manage campaigns (schedule, contacts, pause and resume) |
| callab-campaign-report | Report how a campaign is performing and what to change |
| callab-integrations | See which systems Callab integrates with, what each does, and which ones your workspace has connected |
| callab-webhooks | Work with flows: inbound and outbound webhook automations (inspect, clone, edit, turn on or off, test, run, check executions) |
| callab-dashboard | Headline numbers: how your calls and agents are doing |
| callab-charts | Chart or break down a metric by a dimension or over time |

## Safety

Claude reads before it writes. It states every change and asks you to confirm before creating, updating, publishing, cloning or deleting anything, and before sending a test message to an agent.

## Data and third parties

The plugin itself stores nothing. Its tools read and write data in your Callab workspace through Callab's own API: agents, calls, transcripts, outcomes, campaigns and contacts (which include names and phone numbers).

Callab processes that data with the subprocessors listed in Annex III of the Callab Data Processing Agreement (https://callab.ai/legal/dpa), including telephony (Twilio), speech-to-text (Deepgram), text-to-speech (ElevenLabs), AI models (OpenAI, Groq), content delivery (Cloudflare), monitoring (Datadog) and product analytics (PostHog), plus Callab's cloud hosting providers.

Callab keeps call, transcript and contact data for the life of your account, under the Callab privacy policy. When a customer is flagged as handling personal health data, Callab retains none of it, so neither the agent nor this plugin sees it.

## Links

- Website: https://callab.ai
- Privacy policy: https://callab.ai/legal/privacy
- Terms: https://callab.ai/legal/terms
- Support: https://callab.ai/company/contact
