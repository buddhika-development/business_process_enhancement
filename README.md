# Business Process Enhancement - "mr.Registar"

An AI-assisted business registration platform for Sri Lanka. An applicant fills in a guided multi-step form, uploads the supporting documents, and gets them checked automatically by an AI service. A built-in chatbot answers questions about the registration process along the way.

| Part | What it is | Docs |
|---|---|---|
| [`client_app`](client_app) | Next.js website: registration wizard, chatbot window, public pages | [client_app/README.md](client_app/README.md) |
| [`backend-process`](backend-process) | Flask API: AI document validation and the chatbot | [backend-process/README.md](backend-process/README.md) |

## Table of contents

- [What the project does](#what-the-project-does)
- [How it works](#how-it-works)
- [Technologies used](#technologies-used)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Data model](#data-model)
- [Current status](#current-status)
- [Improvements and reflections](#improvements-and-reflections)
- [Author](#author)

## What the project does

Registering a business normally means collecting several certificates, checking each one by hand, and answering the same questions again and again. This project automates the checking and the answering:

1. **Guided registration.** A four-step wizard collects business details, owner details and supporting documents, and shows a summary at the end.
2. **Instant data checks.** Business name availability, and NIC and name matching for the owner and any landlord, are checked against Supabase as the applicant types.
3. **AI document validation.** The Grama Niladhari (GN) certificate, the property lease and the affidavit are read and judged by Google Gemini against a rulebook, and the verdict and reason come back in seconds.
4. **Registration chatbot.** An assistant on every page answers questions about Sri Lankan business registration.

## How it works

### Architecture

```mermaid
flowchart LR
    User([Applicant])

    subgraph Client[client_app - Next.js]
        Pages[Pages and wizard]
        Actions[Server actions]
        Proxy[API route /api/chatbot]
    end

    subgraph Backend[backend-process - Flask]
        DocAPI[Document validation routes]
        ChatAPI[Chat route]
    end

    Supa[(Supabase<br/>Postgres)]
    Gemini[(Google Gemini)]
    S3[(AWS S3)]

    User --> Pages
    Pages --> Actions
    Pages --> Proxy
    Actions -->|NIC and name checks| Supa
    Actions -->|PDF upload| DocAPI
    Proxy --> ChatAPI
    DocAPI --> Gemini
    DocAPI --> S3
    DocAPI -->|verdict| Supa
    ChatAPI --> Gemini
```

### The registration process

```mermaid
sequenceDiagram
    autonumber
    actor A as Applicant
    participant UI as Next.js wizard
    participant SA as Server actions
    participant DB as Supabase
    participant API as Flask API
    participant LLM as Gemini
    participant S3 as AWS S3

    Note over A,SA: Step 1 - business details
    A->>UI: Fill in business details
    UI->>SA: submitBusinessDetails
    SA->>DB: Business name taken? Landlord NIC valid?
    DB-->>SA: Result
    SA-->>UI: Success or field errors

    Note over A,SA: Step 2 - owner details
    A->>UI: Fill in owner details
    UI->>SA: SubmitBusinessOwnerDetails
    SA->>DB: Owner NIC and name valid?
    DB-->>SA: Result
    SA-->>UI: Success or field errors

    Note over A,S3: Step 3 - supporting documents
    A->>UI: Upload GN certificate, lease, affidavit
    UI->>SA: handleBusinessSupportDocumentUpload
    loop gnc, lease, affidavit
        SA->>API: POST /api/document-validate/type
        API->>API: Extract PDF text
        API->>LLM: Validation prompt with structured output
        LLM-->>API: validity, reason, extracted fields
        API->>S3: Store the file
        API->>DB: Insert row into business_document
        API-->>SA: Result as JSON
    end
    SA-->>UI: Success or per-document reasons

    Note over A,UI: Step 4 - review and confirm
    UI-->>A: Summary of all steps
    Note over UI,DB: Final save and confirmation email are not wired up yet
```

### How the AI validation works

- **Text extraction, not vision.** `pypdf` pulls the text out of the uploaded PDF.
- **Rulebook prompts.** Each document type has a prompt template with explicit rules (for example, a GN certificate must show Sri Lankan citizenship, a Grama Niladhari issuer, and an issue date under 6 months old). Today's date and the expected name are inserted into the prompt.
- **Structured output.** Gemini is called through LangChain with `with_structured_output(<Pydantic model>)`, so it replies with typed fields (`document_validity`, `reason_for_success_or_false`, extracted name, email, date) instead of free text. There is no manual JSON parsing.
- **Judgement stays with the model.** The date, name and issuer rules are applied by Gemini. No separate code re-checks them.
- **Beyond the verdict.** The file is stored in S3 and the result is saved in Supabase.

### How the chatbot works

- The chat window posts the question and conversation history to the Next.js route `/api/chatbot`, which forwards it to Flask.
- The backend builds one prompt (instructions, history, question) and calls Gemini once.
- **Strict instructions:** act as an officer of the Sri Lankan Business Registration Department, answer only about business registration, reply in HTML limited to `<p>`, `<ul>`, `<ol>`, `<li>` and `<a>`, keep answers short, and refuse off-topic questions with a fixed sentence.
- **Knowledge base:** none. It answers from those instructions and Gemini's training knowledge, with no retrieval or database lookup.
- If the AI service is unreachable, the window shows a few canned keyword-based answers.

## Technologies used

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Next.js 15.5 (App Router, Turbopack) | Pages, server actions, API routes |
| Frontend | React 19, TypeScript 5 | UI and type safety |
| Frontend | Tailwind CSS 4, Lucide icons | Styling and icons |
| Frontend | Nodemailer | Email sending through Gmail |
| Backend | Python, Flask 3.1 | REST API with blueprints |
| AI | Google Gemini via LangChain (`langchain-google-genai`) | Document judgement and chatbot |
| AI | Pydantic structured output | Typed model replies |
| Documents | pypdf | PDF text extraction |
| Storage | AWS S3 (`boto3`) | Uploaded document storage |
| Database | Supabase (Postgres) | Registration data, NIC records, validation results |

## Repository structure

```
business_process_enhancement/
├── README.md                  # This file
├── client_app/                # Next.js website
│   ├── README.md
│   └── src/
│       ├── actions/           # Server actions for each wizard step
│       ├── app/               # Pages and API routes
│       ├── components/        # Layout and UI components
│       ├── lib/               # Supabase queries, email templates
│       ├── navigation/
│       └── types/
└── backend-process/           # Flask API
    ├── README.md
    ├── app.py
    └── app/
        ├── route/             # health, document validation, chat
        ├── services/          # chat service
        ├── libs/              # Gemini, Supabase, prompt templates
        └── utils/             # PDF reader, S3, DB insert, scraper
```

## Getting started

You need **Node.js 18+**, **Python 3.10+**, a **Supabase** project, a **Google AI API key**, and an **AWS** account with S3 buckets. Full setup and environment variables are in each part's README.

**1. Start the backend** (see [backend-process/README.md](backend-process/README.md)):

```powershell
cd backend-process
python -m venv venv
venv\Scripts\activate
pip install -r rerequirements.txt
python app.py
```

Set `PORT=8000` in `backend-process/.env` so it matches the website's default.

**2. Start the website** (see [client_app/README.md](client_app/README.md)):

```powershell
cd client_app
npm install
npm run dev
```

Open http://localhost:3000 and start from **Business Registration**.

## Data model

| Table | Written by | Holds |
|---|---|---|
| `nic_details` | Reference data | NIC numbers and full names used for matching |
| `business_details` | Website | Business name, type, category, address, property status |
| `business_owners` | Website | Owner contact and address details |
| `business_landlords` | Website | Landlord NIC and contact for rented premises |
| `business_document` | Backend | Validation verdict, reason and S3 location of each document |

## Current status

| Area | Status |
|---|---|
| Public pages (home, About Us, Contact Us) | Done |
| Wizard steps 1 and 2 with Supabase checks | Done |
| Document validation (GN certificate, lease, affidavit) | Done |
| Chatbot | Done |
| Step 4: saving the business, owner and documents | Not wired up yet |
| Confirmation email | Route exists, templates empty, never called |
| PHI and NIC document validators | Prompts written, no API routes |
| Contact forms | Display only |
| Automated tests | None |

## Improvements and reflections

> This section is for the author to complete after taking time away from the project and reviewing it with fresh eyes.

### Overall reflection

_What worked well, what felt harder than expected, and what I would approach differently._

### Improvement ideas

| # | Area | What I noticed | Proposed improvement | Priority | Status |
|---|---|---|---|---|---|
| 1 | | | | | Idea |
| 2 | | | | | Idea |
| 3 | | | | | Idea |

### Lessons learned

_Technical and process lessons from building this project._

### Roadmap

- [ ] _Next change to make_
- [ ] _Following change_

## Author

Buddhika Madusanka
