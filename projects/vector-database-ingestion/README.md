# Vector Database Ingestion

Document ingestion pipeline: Google Drive files are embedded with OpenAI and stored in a Supabase vector store for RAG retrieval.

## Stack
n8n · Google Drive · OpenAI Embeddings · Supabase Vector Store

## Workflow
`workflow.json` — sanitised n8n export.

Import the workflow JSON into n8n, then reconnect your own credentials and replace placeholder IDs (sheets, chats, webhooks) with your own. Credential references and private IDs were stripped before publishing.

## Design notes
- Structured inputs and rubric-style validation to reduce LLM hallucination.
