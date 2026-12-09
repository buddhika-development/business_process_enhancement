# Backend - AI Document Validation and Chatbot API

A Flask API that sits behind the business registration website. It does two jobs:

1. **Document validation.** It reads an uploaded PDF, asks Google Gemini to judge it against a rulebook, stores the file in AWS S3 and records the verdict in Supabase.
2. **Chatbot.** It answers questions about Sri Lankan business registration through a prompt-driven Gemini assistant.

Part of the [Business Process Enhancement](../README.md) project. The website that calls this API is in [`../client_app`](../client_app/README.md).

## Table of contents

- [Technology stack](#technology-stack)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [API reference](#api-reference)
- [Data it writes](#data-it-writes)
- [Known limitations](#known-limitations)

## Technology stack

| Area | Technology |
|---|---|
| Web framework | Flask 3.1 with blueprints and an app factory |
| LLM | Google Gemini through `langchain-google-genai` and LangChain |
| Structured output | Pydantic models via `with_structured_output(...)` |
| PDF text extraction | `pypdf` |
| File storage | AWS S3 through `boto3` |
| Database | Supabase (Postgres) through `supabase-py` |
| Configuration | `python-dotenv`, `Config` classes for development and production |

## How it works

### Component overview

```mermaid
flowchart TD
    Client[Next.js client]
    subgraph Flask[Flask app]
        Health[Health route]
        DocRoute[Document route<br/>/api/document-validate]
        ChatRoute[Chat route<br/>/api/chatbot]
        Scraper[Document scraper]
        ChatSvc[Chat service]
        Pdf[PDF reader]
        Sel[Prompt selector and validators]
        Bot[ChatBot prompt]
        S3Store[S3 store]
        DbInsert[DB insert]
    end
    Gemini[(Google Gemini)]
    S3[(AWS S3)]
    Supa[(Supabase)]

    Client --> DocRoute --> Scraper
    Client --> ChatRoute --> ChatSvc --> Bot
    Scraper --> Pdf
    Scraper --> Sel
    Scraper --> S3Store
    DocRoute --> DbInsert
    Sel --> Gemini
    Bot --> Gemini
    S3Store --> S3
    DbInsert --> Supa
```

### Document validation flow

1. The client posts a PDF to `/api/document-validate/{gnc | lease | affidavit}`.
2. `pdfReader.py` extracts the text with pypdf.
3. `PromptSelector.py` picks the validator class for the document key and fills its rulebook prompt with the PDF text, the expected name and address, and today's date.
4. Gemini is called with `with_structured_output(<PydanticModel>)`, so the reply comes back as typed fields:
   `document_validity`, `reason_for_success_or_false`, plus the extracted name, email, date and letter owner.
5. `s3ObjectStore.py` uploads the file to a document-specific bucket.
6. `supportDocument.py` inserts the verdict into the Supabase `business_document` table.
7. The route returns the result as JSON, including `persist_location` (the S3 URL).

The rules live inside the prompts (for example, a GN certificate must show Sri Lankan citizenship, a Grama Niladhari or Divisional Secretariat issuer, and an issue date no older than 6 months). Gemini applies them. No deterministic code re-checks the verdict.

| Key | Validator | Route |
|---|---|---|
| `gnc` | Grama Niladhari certificate | `/gnc` |
| `lease` | Lease or tenancy agreement | `/lease` |
| `affidavit` | Affidavit | `/affidavit` |
| `phi` | Public Health Inspector certificate | none yet |
| `nic` | NIC document | none yet |

### Chatbot flow

1. The client posts `query` and `history` to `/api/chatbot/chat`.
2. `ChatBot.py` builds one prompt: fixed instructions, the conversation so far, and the new question.
3. Gemini is called once with a plain `invoke()` and returns HTML.
4. The route returns `{ "content": "<p>...</p>" }`.

**Instructions given to the model:** act as an officer of the Sri Lankan Business Registration Department; reply only in valid HTML using `<p>`, `<ul>`, `<ol>`, `<li>` and `<a>`; keep answers under about 150 words; and refuse anything outside business registration with a fixed sentence.

**Knowledge base:** none. The bot uses only these instructions and Gemini's own training knowledge. There is no retrieval step and no database lookup.

## Project structure

```
backend-process/
├── app.py                         # Entry point, creates and runs the app
├── rerequirements.txt             # Python dependencies (UTF-16 encoded)
└── app/
    ├── __init__.py                # App factory, registers blueprints
    ├── Config.py                  # Environment-based settings
    ├── route/
    │   ├── health.py              # GET /
    │   ├── documentValidate.py    # /api/document-validate/*
    │   └── chat.py                # /api/chatbot/*
    ├── services/
    │   └── chat_service.py        # Calls the ChatBot prompt
    ├── libs/
    │   ├── gemini_connection.py   # LangChain Gemini client
    │   ├── SupabaseClient.py      # Supabase client
    │   └── prompt_generator/
    │       ├── Prompt.py          # Abstract base class
    │       ├── PromptSelector.py  # Document key to validator
    │       └── PromptTemplates/   # GramaNiladari, Lease, Affidavit, PHI, NIC, ChatBot
    └── utils/
        ├── DocumentContentScraper.py  # Orchestrates PDF, prompt, LLM and S3
        ├── pdfReader.py               # pypdf text extraction
        ├── s3ObjectStore.py           # boto3 upload
        ├── bareKeyValidator.py        # API key check (not wired in yet)
        └── databaseAction/
            └── supportDocument.py     # Insert into business_document
```

## Getting started

**Prerequisites:** Python 3.10 or newer, a Google AI API key, an AWS account with S3 buckets, and a Supabase project.

```powershell
cd backend-process
python -m venv venv
venv\Scripts\activate
pip install -r rerequirements.txt
```

Create a `.env` file (see below), then run:

```powershell
python app.py
```

The server starts on the `PORT` you set. The website expects the API at `http://localhost:8000/api`, so use `PORT=8000`.

On macOS or Linux, activate the environment with `source venv/bin/activate`.

### S3 buckets

Create these buckets in your AWS region before using the validation routes:

- `gramanilaradi-certificate`
- `lease-certificate`
- `affidavit-certificate`

## Environment variables

| Variable | Description |
|---|---|
| `PORT` | Port Flask listens on. Use `8000` to match the website's default |
| `FLASK_ENV` | `development` (debug on) or `production` (debug off) |
| `GOOGLE_API_KEY` | Google AI API key used by LangChain |
| `MODEL_NAME` | Gemini model name to use |
| `AWS_ORIGIN` | AWS region of the buckets, for example `us-east-1` |
| `AWS_ACCESS_KEY_ID` | AWS access key |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `SUPABASE_URL` | Supabase project URL |
| `SUPABASE_ANON_KEY` | Supabase anon key |

```env
PORT=8000
FLASK_ENV=development
GOOGLE_API_KEY=your-google-api-key
MODEL_NAME=your-gemini-model-name
AWS_ORIGIN=us-east-1
AWS_ACCESS_KEY_ID=your-aws-access-key-id
AWS_SECRET_ACCESS_KEY=your-aws-secret-access-key
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-supabase-anon-key
```

Never commit `.env`. It is already listed in `.gitignore`.

## API reference

### Health

| Method | Path | Response |
|---|---|---|
| GET, POST, PUT, PATCH | `/` | `{ "message": "Backend is healthy" }` |
| GET, POST, PUT, PATCH | `/api/document-validate/` | `{ "message": "Document validator route is healthy" }` |
| GET | `/api/chatbot/` | `{ "status": "Health" }` |

### Document validation

All three endpoints take `multipart/form-data` and return `200` with the validation result, `400` if the file is missing, or `500` with `{ "error": "..." }`.

| Endpoint | File field | Other fields |
|---|---|---|
| `POST /api/document-validate/gnc` | `gnc` | `name` |
| `POST /api/document-validate/lease` | `lease` | `name`, `address` |
| `POST /api/document-validate/affidavit` | `affidavit` | `name`, `address` |

Example response:

```json
{
  "document_validity": true,
  "reason_for_success_or_false": "Issued by the Grama Niladhari within the last 6 months.",
  "gramasewaka_name": "...",
  "email": "...",
  "date": "2025-08-14",
  "letter_owner": "...",
  "persist_location": "https://gramanilaradi-certificate.s3.us-east-1.amazonaws.com/..."
}
```

The lease and affidavit responses use `name` in place of `gramasewaka_name`.

### Chatbot

`POST /api/chatbot/chat` accepts JSON or form data.

```json
{
  "query": "What documents do I need to register a business?",
  "history": [
    { "role": "user", "text": "Hello" },
    { "role": "assistant", "text": "<p>Hi, how can I help?</p>" }
  ]
}
```

`history` can be a list or a JSON string. Each item needs `role` (`user`, `bot`, `assistant` or `ai`) and `text`.

Response: `{ "content": "<p>...</p>" }`

## Data it writes

Each validated document adds one row to Supabase `business_document`:

| Column | Meaning |
|---|---|
| `responsible_person_position` | `Gramasewaka`, `Leaser` or `Affidavit provider` |
| `responsible_person_name` | Name found on the document |
| `responsible_person_contact` | Email found on the document |
| `persist_location` | S3 URL of the stored file |
| `authenticity` | The model's validity verdict |
| `reason` | The model's explanation |
| `applicant_name` | Owner named in the letter |

## Known limitations

- **PDF text only.** There is no OCR, so scanned or photographed documents yield no text for the model to judge.
- **Stamps and signatures are not verified.** The model only sees extracted text.
- **Name and address matching depends on the caller.** The routes read `name` and `address` from the form, and the website does not send them yet.
- **No authentication or CORS setup** on the routes.
- **No file type or size validation** on uploads.
- **Chat history key.** The backend reads `text` from each history item, while the website currently sends `content`.
- **No tests.**
