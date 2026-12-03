<div align="center">

# 🩺 Clinexa – AI Health Labs

### An AI-Powered Patient Intake and Clinical Reasoning Assistant

**Turn unstructured patient narratives into structured clinical summaries for healthcare-provider review.**

Developed as part of the **Health and Pixels Hackathon**.

</div>

---

## 📌 Overview

Clinexa is an AI-assisted clinical intake application that uses Google's Gemini models to process free-text patient symptom descriptions and convert them into structured summaries.

A patient or operator can enter a narrative describing symptoms and relevant history. Clinexa sends that text to the Gemini API and receives a structured response containing a brief summary, extracted symptoms, possible causes, red flags, a risk score, and an urgency category.

The application also includes a clinical dashboard where saved intake records can be searched and reviewed.

## 🎯 Problem Statement

Patient-reported symptoms are often shared as unstructured descriptions. Reviewing these narratives and identifying important details can take time, particularly when information needs to be organized before a clinician reviews the case.

Clinexa explores how generative AI can assist with the initial organization of patient-provided information by:
- Summarizing free-text symptom descriptions.
- Extracting symptoms into a structured list.
- Highlighting potential red-flag indicators for review.
- Presenting possible causes as clinical context.
- Organizing submitted cases in a review dashboard.

## 💡 How Clinexa Works

1. **Enter patient information** – Provide symptoms, their duration, and relevant clinical history in natural language.
2. **Submit for analysis** – The frontend sends the narrative to the Gemini API.
3. **Generate structured output** – Gemini returns a JSON response following a predefined schema.
4. **Review the summary** – Clinexa displays the summary, extracted symptoms, possible causes, red flags, risk score, and urgency category.
5. **Save the intake** – The generated record is stored in browser local storage.
6. **Review the clinical queue** – Open the dashboard to search and inspect saved records.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📝 Natural-language patient intake | Enter symptoms and clinical notes in free-text format. |
| 🧠 AI-powered narrative synthesis | Generate a concise summary from the patient's description. |
| 🔎 Symptom extraction | Identify and display symptoms found in the narrative. |
| 🧩 Differential context | Present possible causes as contextual information for clinician review. |
| 🚩 Red-flag identification | Highlight warning signs returned by the AI analysis. |
| 📊 Risk scoring | Display an AI-generated risk score on a 0–100 scale. |
| 🚦 Urgency categorization | Categorize the generated result as Low, Medium, High, or Emergency. |
| 🩺 Clinical dashboard | Browse and review previously saved intake records. |
| 🔍 Record search | Filter records by case ID, symptom narrative, or generated summary. |
| 💾 Local persistence | Retain submitted records in the browser using `localStorage`. |
| 🎙️ Voice-assistant component | The codebase includes a Gemini Live API audio-assistant component for voice interaction with a generated report; it is not currently connected to the main application flow. |

## 🧠 AI Models and Integration

### Gemini 3 Flash Preview — Structured Clinical Intake

The main symptom-analysis workflow uses the Google GenAI SDK and the `gemini-3-flash-preview` model.

The service:
- Accepts the patient's free-text symptom narrative.
- Uses a clinical-intake system instruction to guide the analysis.
- Requests a JSON response using a predefined response schema.
- Parses the response into the application's `AIAnalysis` structure.

The structured output contains:

| Field | Purpose |
|---|---|
| `briefSummary` | Human-readable summary of the patient narrative. |
| `extractedSymptoms` | List of symptoms identified in the input. |
| `possibleCauses` | Potential causes provided for clinical context. |
| `redFlags` | Warning signs that may require urgent review. |
| `riskScore` | AI-generated score from 0 to 100. |
| `urgency` | One of Low, Medium, High, or Emergency. |

### Gemini Live API — Voice Assistant Component

The repository also contains a `ClinicalAssistant` component that uses the Gemini Live API with the `gemini-2.5-flash-native-audio-preview-12-2025` model.

The component is designed to:
- Capture microphone input.
- Stream audio to the Live API.
- Receive generated audio responses.
- Display transcribed user and assistant messages.
- Provide report-specific context to the assistant.

**Integration note:** This component is present in the source code but is not imported into the current `App.tsx` page flow. It should therefore be treated as an additional implementation component, not as a voice feature currently accessible from the main UI.

## 🏗️ High-Level Architecture

```text
                   Patient / Operator
                           |
                 Enter Symptom Narrative
                           |
                     React Frontend
                           |
                   PatientIntake Page
                           |
                   analyzeSymptoms()
                           |
                    Google GenAI SDK
                           |
                 Gemini 3 Flash Preview
                           |
                Schema-Constrained JSON
                           |
                    AIAnalysis Object
                           |
              +------------+-------------+
              |                          |
        Summary Display             Save Intake
              |                          |
       SummaryCard Component        localStorage
                                         |
                                  Doctor Dashboard
                                         |
                             Search and Review Records


      Additional component in repository:
      ClinicalAssistant.tsx
              |
        Microphone Audio
              |
        Gemini Live API
              |
      Generated Audio / Transcription
```

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend framework | React 19 |
| Programming language | TypeScript |
| Build tool and development server | Vite 6 |
| Generative AI | Google Gemini API |
| AI integration SDK | `@google/genai` |
| Main analysis model | `gemini-3-flash-preview` |
| Live audio model | `gemini-2.5-flash-native-audio-preview-12-2025` |
| UI styling | Tailwind CSS |
| Icons | Lucide React |
| Browser persistence | Local Storage |

## 📂 Project Structure

```text
clinexa---ai-health-labs/
│
├── components/
│   ├── ClinicalAssistant.tsx   # Gemini Live API voice assistant component
│   ├── Layout.tsx              # Main application layout and navigation
│   └── SummaryCard.tsx         # Structured AI analysis display
│
├── pages/
│   ├── PatientIntake.tsx       # Patient narrative input and AI analysis
│   └── DoctorDashboard.tsx     # Saved intake records and search
│
├── services/
│   └── geminiService.ts        # Gemini API integration and response schema
│
├── App.tsx                     # Application state and page routing
├── index.tsx                   # React application entry point
├── index.html                  # HTML document and base styling
├── types.ts                    # TypeScript interfaces and page definitions
├── package.json                # Dependencies and scripts
├── tsconfig.json               # TypeScript configuration
└── vite.config.ts              # Vite configuration and environment variables
```

## 🚀 Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Google AI Studio API key with access to the configured Gemini models

### 1. Clone the repository

```bash
git clone https://github.com/Sakethram14/Clinexa-.git
cd Clinexa-
```

### 2. Navigate to the application directory

```bash
cd "clinexa---ai-health-labs health and pixels hackathon"
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure the Gemini API key

Create a `.env.local` file in the application directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The Vite configuration maps this environment variable to the key consumed by the Google GenAI SDK in the frontend.

> **Security warning:** This project currently initializes the Gemini SDK in browser-side code and exposes the configured key through the Vite build configuration. Do not use a personal or unrestricted API key in a public production deployment. For production, move Gemini requests behind a server-side API, keep the key in server-side environment variables, and apply appropriate authentication, rate limits, and access controls.

### 5. Start the development server

```bash
npm run dev
```

Open the local URL printed by Vite in your terminal. The Vite configuration uses port `3000` by default.

### 6. Build for production

```bash
npm run build
```

To preview the generated production build locally:

```bash
npm run preview
```

## ⚕️ Responsible Use, Privacy, and Limitations

Clinexa is a hackathon prototype intended to demonstrate AI-assisted organization of patient narratives. It is **not a diagnostic system, medical device, or substitute for a qualified healthcare professional**.

Please keep the following limitations in mind:

- AI-generated summaries, possible causes, red flags, risk scores, and urgency labels may be incomplete or incorrect. They must be reviewed by a qualified clinician.
- The displayed risk score and urgency category are generated by the model; the repository does not establish that they are clinically validated or calibrated.
- The interface contains references to encryption and HIPAA, but the inspected implementation does not establish HIPAA compliance or end-to-end encryption.
- Intake records are stored in browser `localStorage`. This is not a secure medical-record storage system and does not provide server-side access control or multi-user data isolation.
- The Gemini API key is currently configured for frontend use. A server-side proxy is recommended before any public deployment.
- Do not enter real patient-identifiable or sensitive health information into this prototype unless an appropriately reviewed privacy and security setup is in place.
- The voice-assistant component is present in the repository but is not wired into the main application flow.

**Never use Clinexa's output alone to make a diagnosis, prescribe treatment, or decide whether emergency care is necessary.**

## 🏆 Hackathon Project

Clinexa was developed for the **Health and Pixels Hackathon**, as indicated by the project directory in the repository.

The project explores the use of generative AI to organize patient-reported symptoms into structured information that can support, but never replace, professional clinical review.

## 🔗 Repository

- **GitHub:** [Sakethram14 / Clinexa-](https://github.com/Sakethram14/Clinexa-)
- **Project directory:** [`clinexa---ai-health-labs health and pixels hackathon`](https://github.com/Sakethram14/Clinexa-/tree/main/clinexa---ai-health-labs%20health%20and%20pixels%20hackathon)

---

<div align="center">

**Clinexa — Supporting clearer clinical intake through responsible AI.**

</div>
