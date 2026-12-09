# Use-case document (schemaVersion 3)

Saved with `upsert_use_case` as `{ "id": "<uuid>", "document": { … } }`. The dashboard
validates it before rendering and deploying, so the shape below is a contract.

```jsonc
{
  "id": "<the same uuid as the upsert id>",
  "schemaVersion": 3,
  "title": "Demo booking for Acme",
  "summary": "Two or three sentences: who calls whom, why, and what success is.",
  "agent": {
    "name": "Sara",
    "languages": ["en-US"],             // codes only; the first is the default
    "voice": "<voice_id from list_voices>", // or null + a requiredInputs entry
    "maxCallDuration": 10,              // whole minutes, 1 to 60
    "whoTalksFirst": "agent",           // "agent" | "human"
    "beginMessage": "Hi, this is Sara from Acme…",
    "systemPrompt": "The full prompt the deployed agent runs with.",
    "tools": [
      {
        "name": "create_crm_lead",
        "description": "What the agent uses it for and when.",
        "standsInFor": "HubSpot",
        "stubResponse": "{\"ok\":true}",   // optional: what the stub answers
        "webhook": null                    // or { url, method, headers, body } when the user gave a real endpoint
      }
    ],
    "postCallOutcomes": [
      { "name": "meeting_booked", "description": "Whether a demo was booked." }
    ]
  },
  "knowledgeBase": {                    // null only when no grounding is needed
    "name": "Acme product FAQ",
    "sources": [{ "kind": "url", "url": "https://acme.com/faq", "name": "FAQ" }]
  },
  "campaign": {                         // null only for a text deployment or widget
    "direction": "outbound",            // "inbound" | "outbound"
    "phoneNumber": null,                // E.164 or a number's nickname; null if not chosen
    "timezone": "Europe/Paris",         // IANA
    "daysOfWeek": ["mon", "tue", "wed", "thu", "fri"],
    "callWindow": { "from": "09:00", "to": "18:00" },
    "retries": { "attempts": 2, "delayMinutes": 60 },  // attempts after the first call
    "contactSelection": { "sources": [], "tags": ["warm-lead"], "categories": [] },
    "dynamicVariables": { "first_name": "contact.first_name" }
  },
  "requiredInputs": [
    { "label": "HubSpot access", "description": "What the user must still supply." }
  ],
  "acceptanceCriteria": ["Books a demo when the lead agrees to one."],
  "testScenarios": [
    {
      "name": "Interested lead books a demo",
      "steps": ["Answers and confirms identity", "Says they are interested", "Picks Tuesday 10:00"],
      "successCriteria": "The agent confirms a Tuesday 10:00 demo and ends politely."
    }
  ]
}
```

Rules:
- URLs and files the user gives for grounding go in `knowledgeBase.sources` (http(s)
  only), never in `requiredInputs`.
- `requiredInputs` is only for what is neither a URL nor a file (credentials, a decision).
- Never write `deployment`; the dashboard's deploy writes it.
