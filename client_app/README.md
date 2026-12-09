# Client App - Business Registration Website ("mr.Registar")

A Next.js website that guides an applicant through registering a business in Sri Lanka. It collects the business and owner details in a multi-step form, checks them against Supabase, sends the supporting documents to the AI backend for validation, and offers a chatbot that answers registration questions.

Part of the [Business Process Enhancement](../README.md) project. The API this app calls is in [`../backend-process`](../backend-process/README.md).

## Table of contents

- [Features](#features)
- [Technology stack](#technology-stack)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Supabase tables used](#supabase-tables-used)
- [Backend endpoints used](#backend-endpoints-used)
- [Scripts](#scripts)
- [Current status](#current-status)

## Features

- **Public pages:** home (hero, why choose us, highlights, process steps, contact), About Us, Contact Us.
- **Four-step registration wizard** at `/BusinessRegistration` with a review summary at the end.
- **Live checks** against Supabase: business name availability, and NIC and name matching for the owner and landlord.
- **AI document validation:** the GN certificate, property ownership (lease) document and affidavit are validated by the backend.
- **Floating chatbot** on every page, with canned answers if the AI service is unreachable.
- **Email route** built on Nodemailer and Gmail, ready for confirmation emails.

## Technology stack

| Area | Technology |
|---|---|
| Framework | Next.js 15.5 (App Router, Turbopack) |
| UI | React 19, Tailwind CSS 4, Lucide icons, `react-loading-indicators` |
| Language | TypeScript 5 |
| Data | Supabase through `@supabase/supabase-js` |
| Email | Nodemailer (Gmail SMTP) |
| Form handling | React `useActionState` with Next.js Server Actions |
| Backend calls | `fetch` to the Flask API from server actions and an API route |

## How it works

### Registration wizard

```mermaid
sequenceDiagram
    autonumber
    actor A as Applicant
    participant UI as Wizard page
    participant SA as Server actions
    participant DB as Supabase
    participant API as Flask API

    A->>UI: Step 1 - business details
    UI->>SA: submitBusinessDetails
    SA->>DB: Name taken? Landlord NIC and name valid?
    DB-->>SA: Result
    SA-->>UI: Success or field errors

    A->>UI: Step 2 - owner details
    UI->>SA: SubmitBusinessOwnerDetails
    SA->>DB: Owner NIC and name valid?
    DB-->>SA: Result
    SA-->>UI: Success or field errors

    A->>UI: Step 3 - upload documents
    UI->>SA: handleBusinessSupportDocumentUpload
    SA->>API: POST gnc, lease, affidavit
    API-->>SA: Validity and reason for each
    SA-->>UI: Success or per-document reasons

    A->>UI: Step 4 - review and confirm
    Note over UI: Final save and email are not wired up yet
```

Each step is a client component holding its own form state. `BusinessRegistration/page.tsx` keeps the data from all steps in React state, so the applicant can go back and forth, and shows the summary at step 4.

### Chatbot

`FloatingChatButton` toggles `ChatWindow`. The window posts the question and the conversation history to the Next.js route `/api/chatbot`, which forwards it to the Flask endpoint `/chatbot/chat`. The reply is HTML (paragraphs, lists and links) and is rendered in the chat bubble. If the request fails, the window falls back to a few keyword-based canned answers.

### Server-side only code

Server actions (`src/actions`) and the API routes (`src/app/api`) run on the server. They call the backend URL from `NEXT_PUBLIC_BACKEND_URL`, so the browser never needs direct access to the Flask API for registration.

## Project structure

```
client_app/
├── package.json
├── next.config.ts
├── postcss.config.mjs
├── tsconfig.json
├── public/                              # Static assets
└── src/
    ├── actions/                         # Server actions, one per wizard step
    │   ├── BusinessDetailsFormAction.ts
    │   ├── BusinessOwnerDetailsFormAction.ts
    │   └── BusinessSupportDocumentForm.ts
    ├── app/
    │   ├── layout.tsx                   # Header, footer, floating chat button
    │   ├── page.tsx                     # Home page
    │   ├── (BaseNavigation)/
    │   │   ├── Aboutus/page.tsx
    │   │   ├── BusinessRegistration/page.tsx   # The wizard
    │   │   └── ContactUs/page.tsx
    │   ├── api/
    │   │   ├── chatbot/route.ts         # Proxy to the Flask chatbot
    │   │   └── sendMail/route.ts        # Nodemailer email sender
    │   └── styles/globals.css
    ├── components/
    │   ├── layout/
    │   │   ├── BusinessRegistration/    # The three form steps
    │   │   ├── Global/                  # Header, footer, instant contact
    │   │   └── HomePage/                # Home page sections
    │   └── ui/
    │       ├── Global/                  # ChatWindow, FloatingChatButton, Logo
    │       └── Title/                   # Heading components
    ├── lib/
    │   ├── databaseActions/             # Supabase queries per table
    │   ├── emailTemplates/              # HTML email templates (empty so far)
    │   └── supabase/supabaseClient.ts
    ├── navigation/mainNavigation.ts
    └── types/                           # Form state and response types
```

## Getting started

**Prerequisites:** Node.js 18 or newer, a Supabase project, and the backend running (see its [README](../backend-process/README.md)).

```powershell
cd client_app
npm install
```

Create `.env.local` (see below), then:

```powershell
npm run dev
```

Open http://localhost:3000.

## Environment variables

Create `client_app/.env.local`:

```bash
NEXT_PUBLIC_BACKEND_URL=http://localhost:8000/api
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
EMAIL_USER=your-gmail-address@gmail.com
EMAIL_PASSWORD=your-gmail-app-password
```

| Variable | Used by | Description |
|---|---|---|
| `NEXT_PUBLIC_BACKEND_URL` | Server actions, chatbot route | Flask base URL, including `/api` |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase client | Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase client | Public anon key |
| `EMAIL_USER` | `/api/sendMail` | Gmail address that sends mail |
| `EMAIL_PASSWORD` | `/api/sendMail` | Gmail app password, not your normal password |

To create a Gmail app password, enable 2-step verification on the account, then generate an app password under Google Account, Security.

Restart the dev server after changing any variable. Files named `.env*` are git-ignored.

## Supabase tables used

| Table | Columns the code uses | Used for |
|---|---|---|
| `nic_details` | `nic_number`, `full_name` | Checking owner and landlord NICs and names |
| `business_details` | `business_name`, `business_type`, `business_category`, `business_address`, `business_city`, `business_state`, `property_owned`, `business_description` | Name availability and saving the business |
| `business_owners` | `owner_nic`, `owner_contact_number`, `owner_fix_contact_number`, `owner_email`, `owner_address_line_one`, `owner_address_line_two`, `owner_city`, `owner_city_postal_code` | Saving the owner |
| `business_landlords` | `business_id`, `landlord_nic`, `landlord_contact` | Saving the landlord of rented premises |

The backend also writes to a `business_document` table. See its README.

## Backend endpoints used

| Called from | Request | Purpose |
|---|---|---|
| `ChatWindow` via `/api/chatbot` | `POST {BACKEND}/chatbot/chat` with `query` and `history` | Chatbot answers |
| `BusinessSupportDocumentForm.ts` | `POST {BACKEND}/document-validate/gnc` with field `gnc` | GN certificate check |
| `BusinessSupportDocumentForm.ts` | `POST {BACKEND}/document-validate/lease` with field `lease` | Property ownership check |
| `BusinessSupportDocumentForm.ts` | `POST {BACKEND}/document-validate/affidavit` with field `affidavit` | Affidavit check |

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Development server with Turbopack |
| `npm run build` | Production build |
| `npm start` | Serve the production build |

## Current status

| Area | Status |
|---|---|
| Public pages and navigation | Done |
| Step 1 and 2 validation against Supabase | Done |
| Step 3 document validation through the backend | Done |
| Chatbot | Done |
| Saving the business, owner and documents at step 4 | Not wired up (the calls are commented out) |
| Confirmation email | Route exists but is never called, and the templates are empty |
| Contact forms | Display only |
| Tests | None |
