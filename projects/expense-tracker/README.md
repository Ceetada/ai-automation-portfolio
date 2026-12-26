# Expense Tracker Agent

Conversational expense tracking on Telegram: Gemini agent with memory logs and reads expenses in Google Sheets and alerts a manager by email.

## Stack
n8n · Google Gemini · Telegram · Google Sheets · Gmail

## Workflow
`workflow.json` — sanitised n8n export.

Import the workflow JSON into n8n, then reconnect your own credentials and replace placeholder IDs (sheets, chats, webhooks) with your own. Credential references and private IDs were stripped before publishing.

## Design notes
- Structured inputs and rubric-style validation to reduce LLM hallucination.
