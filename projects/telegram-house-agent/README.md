# Telegram House Agent

AI real-estate agent on Telegram: voice/text enquiries, transcription, RAG over property knowledge base, lead capture, availability checks and viewing scheduling.

## Stack
n8n · OpenAI · Supabase Vector Store · Google Sheets · Google Calendar · Gmail · Telegram

## Workflow
`workflow.json` — sanitised n8n export.

Import the workflow JSON into n8n, then reconnect your own credentials and replace placeholder IDs (sheets, chats, webhooks) with your own. Credential references and private IDs were stripped before publishing.

## Design notes
- Structured inputs and rubric-style validation to reduce LLM hallucination.
