# Voice Booking Agent (ElevenLabs + n8n)

Voice agent built alongside ElevenLabs: callers check availability and book appointments; n8n webhooks run a Gemini agent that checks Google Calendar, creates events, sends confirmation email and logs bookings.

## Stack
ElevenLabs · n8n · Google Gemini · Google Calendar · Gmail · Webhooks

## Workflow
`booking.workflow.json` and `confirm-availability.workflow.json` — sanitised n8n exports called by the ElevenLabs voice agent.

Import the workflow JSON into n8n, then reconnect your own credentials and replace placeholder IDs (sheets, chats, webhooks) with your own. Credential references and private IDs were stripped before publishing.

## Design notes
- Structured inputs and rubric-style validation to reduce LLM hallucination.
