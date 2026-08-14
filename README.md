# CareSynth

CareSynth is a React-based post-surgical recovery dashboard prototype with separate patient and doctor views backed by mock data and simulated service calls.

## Overview

CareSynth demonstrates a patient recovery monitoring workflow for post-operative care. The patient view lets a demo patient review recovery status, submit a pain check-in, upload a wound photo for simulated analysis, track medications, review recovery milestones, inspect WhatsApp-style check-in logs, chat with a rule-based assistant, and prepare a message for a doctor.

The doctor view presents the same demo care context from a clinician perspective: patient sorting by risk score, active alert review, patient detail modals, charts for recovery analytics, and a contextual assistant that returns canned insights based on the selected patient and query keywords.

This repository contains a frontend prototype only. There is no backend server, database connection, authentication provider, WhatsApp provider, LLM provider, or deployed API implementation in the source tree.

## Key Features

- Demo login screen with patient and doctor role selection
- Patient dashboard with recovery summary, animated risk gauge, pain status, and report action placeholders
- Daily pain check-in using a slider and toast feedback for high pain values
- Wound photo upload preview with simulated wound analysis from a local API stub
- Medication tracker with local dose completion state
- Recovery timeline with animated progress through mock milestones
- WhatsApp-style automation log viewer using static check-in, reminder, and analysis entries
- Patient chat companion with keyword-based simulated responses
- Doctor dashboard with risk-sorted patient list, dismissible alert feed, patient analytics, and patient detail modal
- Recharts visualizations for pain trends, risk distribution, and medication logging
- Dark/light theme toggle controlled in React state
- UI built from local shadcn/Radix-style components and Lucide icons

## System Architecture

CareSynth is implemented as a client-side React app. `src/App.tsx` owns the main application state, including login status, selected role, selected patient, pain level, modal state, and theme state. It renders patient or doctor component groups and passes mock records from `src/lib/mockData.ts`.

The repository includes a `src/lib/firestoreStubs.ts` file with two local classes:

- `FirestoreStub`, an in-memory Firestore-like collection helper that is exported as `db` but is not wired into the main dashboard flow.
- `APIStub`, a simulated service layer exported as `api`. Components call this for wound analysis, patient chat responses, and AI-style summary generation. These methods use local logic, timers, random values, and console logging rather than external APIs.

```mermaid
flowchart TD
    User[Demo user] --> Login[Login role selector]
    Login --> App[React App state]
    App --> PatientView[Patient dashboard components]
    App --> DoctorView[Doctor dashboard components]
    PatientView --> MockData[src/lib/mockData.ts]
    DoctorView --> MockData
    PatientView --> APIStub[src/lib/firestoreStubs.ts APIStub]
    DoctorView --> LocalLogic[Component-local simulated AI replies]
    APIStub --> SimulatedAI[Keyword/random/mock analysis]
    APIStub --> Console[Console logging for simulated WhatsApp/API calls]
```

## Application Flow

1. The app opens on a demo login screen.
2. The user selects either `Patient` or `Doctor` and clicks `Continue to Dashboard`.
3. Patient mode displays the current mock patient, Sarah Johnson, and related recovery data.
4. Patient actions update component-local React state and show toast notifications.
5. Doctor mode displays mock patients, alerts, analytics, and patient details.
6. Doctor actions such as downloading reports, contacting patients, and sending messages are simulated with toast notifications.

No entered login credentials are validated. The email/password fields, QR login card, Google button, and hospital portal button are visual/demo elements.

## Technology Stack

- React 18
- TypeScript
- Vite
- Radix UI primitives and shadcn-style local UI components
- Lucide React icons
- Recharts
- Sonner toast notifications
- CSS in `src/index.css`, with additional global styles in `src/styles/globals.css`

The root `package.json` is the package used by the top-level Vite project. There is also a secondary `src/package.json` and `src/vite.config.ts` from the generated/source bundle, but the root scripts are the ones used from this repository root.

## Project Structure

```text
.
├── index.html
├── package.json
├── package-lock.json
├── vite.config.ts
├── build/
├── node_modules/
└── src/
    ├── App.tsx
    ├── main.tsx
    ├── index.css
    ├── lib/
    │   ├── mockData.ts
    │   ├── firestoreStubs.ts
    │   ├── ThemeContext.tsx
    │   └── themeUtils.ts
    ├── components/
    │   ├── Login.tsx
    │   ├── common/
    │   ├── doctor/
    │   ├── patient/
    │   ├── figma/
    │   └── ui/
    ├── styles/
    ├── guidelines/
    └── *.md
```

## Important Components

- `src/App.tsx` - top-level routing-by-state between patient and doctor dashboards
- `src/components/Login.tsx` - demo role selector and login UI
- `src/components/patient/SummaryCard.tsx` - patient recovery summary and risk gauge
- `src/components/patient/DailyCheckIn.tsx` - pain slider and check-in submission simulation
- `src/components/patient/WoundUploader.tsx` - image preview and stubbed wound analysis
- `src/components/patient/MedicationTracker.tsx` - local medication dose tracker
- `src/components/patient/WhatsAppLogs.tsx` - static WhatsApp-style check-in log display
- `src/components/patient/AIChat.tsx` - patient chat UI using `APIStub.getAIResponse`
- `src/components/patient/MessageDoctor.tsx` - message form with generated mock patient summary
- `src/components/doctor/Analytics.tsx` - patient selector and Recharts analytics
- `src/components/doctor/PatientList.tsx` - risk-sorted patient list
- `src/components/doctor/AlertFeed.tsx` - dismissible mock alert feed
- `src/components/doctor/PatientDetailModal.tsx` - patient detail view and simulated clinician actions
- `src/components/doctor/DoctorAIChat.tsx` - doctor chat UI with component-local keyword responses
- `src/components/common/RiskGauge.tsx` - animated circular risk score display
- `src/components/common/APIBadge.tsx` - visual endpoint labels for planned/simulated APIs

## Data Model

All visible patient data comes from `src/lib/mockData.ts`. The mock dataset includes:

- 5 patients
- 3 medications for the current patient
- 6 recovery timeline events
- 4 alerts
- 5 chat messages
- 5 WhatsApp-style log entries
- Shared and patient-specific analytics datasets

The data is static JavaScript/TypeScript data loaded in the browser bundle. Patient actions may change local component state during a browser session, but those changes are not persisted.

## Simulated AI Behavior

CareSynth contains AI-themed interactions, but no real model provider is configured in this repository.

Implemented simulations:

- `APIStub.analyzeWoundImage(imageData)` returns either `healing_well` or `needs_attention` using random variation.
- `APIStub.getAIResponse(message, context)` returns canned responses based on keywords such as pain, medication, exercise, or therapy.
- `APIStub.generateAISummary(patientData)` formats a mock patient update string from patient fields.
- `DoctorAIChat.getContextualResponse()` returns canned doctor-facing insights based on keywords and the selected patient name.

There are no OpenAI, Gemini, Anthropic, Azure AI, or other LLM SDK/API calls in the repository.

## Simulated WhatsApp And API Integrations

The UI references WhatsApp automation and displays endpoint badges such as `GET /patient/{id}/summary` and `POST /ai/insight-query`. These are labels and placeholders in the frontend. The repository does not include:

- Twilio or WhatsApp Business API client setup
- Webhook handlers
- Scheduled messaging jobs
- Backend API route implementations
- Request/response validation
- Google Sheets integration
- n8n workflows

`APIStub.sendWhatsAppMessage(to, message)` only logs to the browser console and returns a mock queued status.

## Authentication

Authentication is not implemented. `Login.tsx` stores email and password field values in React state, but `handleContinue()` only calls `onLogin(selectedRole)`. No credentials are checked and no sessions, tokens, roles, permissions, or auth providers are configured.

## Storage

There is no persistent storage layer. The app uses:

- Static mock records in `src/lib/mockData.ts`
- Component-local React state for user interactions
- An unused in-memory `FirestoreStub` class that can mimic basic collection operations during runtime

No Firebase, Firestore, Supabase, SQL, localStorage, or remote database connection is configured in the implemented app.

## Configuration

The repository does not include a `.env.example`, and the source does not reference `process.env` or `import.meta.env` for runtime configuration. No environment variables are required for the current frontend prototype.

## Getting Started

Install dependencies:

```bash
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Build the app:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

The root Vite config sets the dev server port to `3000` and outputs builds to `build/`.

## Implementation Status

Implemented in this repository:

- Frontend dashboard prototype
- Demo patient and doctor role flows
- Mock clinical/recovery data display
- Simulated AI, report, contact, WhatsApp, and API behavior
- Responsive UI components and theme switching

Not implemented in this repository:

- Backend services
- Real authentication or authorization
- Real AI/LLM or computer vision provider integration
- Real WhatsApp, SMS, phone, email, or hospital portal integration
- Database persistence
- n8n workflows or Google Sheets automation
- Tests
- Healthcare compliance controls

## Notes For Production Use

This project is a demo prototype and should not be used for clinical care or real patient data as-is. A production health application would need backend services, persistence, authentication, authorization, audit logging, privacy controls, vendor/compliance review, clinical validation, error handling, and security hardening beyond what is present in this repository.

## Attributions

The source bundle includes `src/Attributions.md`, which notes use of shadcn/ui components under the MIT license and Unsplash photos under the Unsplash license.

