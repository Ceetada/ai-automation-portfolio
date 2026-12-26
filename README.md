# AI Automation Portfolio

LLM-powered workflows with rubric validation, structured inputs and approval gates that keep model output accurate and on-brand.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [Telegram House Agent](projects/telegram-house-agent/) | AI real-estate agent on Telegram: voice/text enquiries, transcription, RAG over property knowledge base, lead capture, availability checks and viewing scheduling. | n8n · OpenAI · Supabase Vector Store · Google Sheets · Google Calendar · Gmail · Telegram |
| [Social Media Content Automation](projects/social-media-content-automation/) | Content-calendar automation: topic research, Gemini drafting, human approval gate, image generation, LinkedIn publishing and calendar updates. | n8n · Google Gemini · Google Sheets · Gmail · LinkedIn |
| [Expense Tracker Agent](projects/expense-tracker/) | Conversational expense tracking on Telegram: Gemini agent with memory logs and reads expenses in Google Sheets and alerts a manager by email. | n8n · Google Gemini · Telegram · Google Sheets · Gmail |
| [Vector Database Ingestion](projects/vector-database-ingestion/) | Document ingestion pipeline: Google Drive files are embedded with OpenAI and stored in a Supabase vector store for RAG retrieval. | n8n · Google Drive · OpenAI Embeddings · Supabase Vector Store |
| [Voice Booking Agent (ElevenLabs + n8n)](projects/voice-booking-agent/) | Voice agent built alongside ElevenLabs: callers check availability and book appointments; n8n webhooks run a Gemini agent that checks Google Calendar, creates events, sends confirmation email and logs bookings. | ElevenLabs · n8n · Google Gemini · Google Calendar · Gmail · Webhooks |

## About
I enjoy building AI workflows, not just on n8n — also on Make.com and Zapier.

## Notes
Workflow exports are sanitised: credential references, webhook/sheet/chat IDs and private data were removed. Import into n8n and reconnect your own accounts to run them.
