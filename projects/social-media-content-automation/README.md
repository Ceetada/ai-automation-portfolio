# Social Media Content Automation

Content-calendar automation: topic research, Gemini drafting, human approval gate, image generation, LinkedIn publishing and calendar updates.

## Stack
n8n · Google Gemini · Google Sheets · Gmail · LinkedIn

## Workflow
`workflow.json` — sanitised n8n export.

Import the workflow JSON into n8n, then reconnect your own credentials and replace placeholder IDs (sheets, chats, webhooks) with your own. Credential references and private IDs were stripped before publishing.

## Design notes
- Structured inputs and rubric-style validation to reduce LLM hallucination.
