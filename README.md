# ⚖️ Madhyastha AI

### An AI-Powered Multilingual Dispute Resolution and Mediation Platform

<p align="center">
  <strong>Multi-Agent AI • Legal RAG • Intelligent Mediation • Voice AI • Arbitration Support</strong>
</p>

<p align="center">
  <a href="https://github.com/ShivakumarSindolli/Madhyastha_AI">GitHub Repository</a> •
  <a href="https://github.com/ShivakumarSindolli">GitHub Profile</a>
</p>

---

## 📌 Overview

Access to timely and affordable dispute resolution remains a significant challenge in India. Civil disputes involving property, tenancy, financial transactions, contracts, employment, and consumer issues can take considerable time and resources to resolve.

**Madhyastha AI** is an AI-powered dispute resolution platform designed to facilitate structured, accessible, and multilingual mediation between individuals.

The platform combines Large Language Models (LLMs), multi-agent AI orchestration, Retrieval-Augmented Generation (RAG), machine learning-based dispute risk assessment, and real-time communication to support the dispute resolution process.

Instead of relying on a single chatbot, Madhyastha AI uses specialized AI agents to handle different stages of mediation, from understanding individual perspectives to identifying common ground, facilitating negotiations, and generating structured settlement documents.

When AI-assisted mediation cannot reach a resolution, the system supports escalation to human mediation, arbitration, and court-filing preparation.

The platform is designed with reference to India's Mediation Act, 2023, Arbitration and Conciliation Act, 1996, and relevant civil procedure frameworks.

## 🎯 Project Objectives

- Make preliminary dispute resolution more accessible.
- Reduce friction in resolving common civil disputes.
- Facilitate neutral and structured negotiations.
- Preserve confidentiality between individual parties during private mediation.
- Retrieve relevant legal precedents using RAG.
- Support multilingual interaction through voice and text.
- Identify disputes that may require early intervention.
- Generate structured settlement agreements and arbitration briefs.
- Provide escalation pathways when AI mediation is unsuccessful.

---

## ✨ Key Features

### 1. 🤖 Multi-Agent AI Mediation

The platform uses five specialized AI agents, each responsible for a specific stage of dispute resolution.

- Caucus Interviewer
- Synthesis Analyst
- Joint Mediator
- Agreement Drafter
- Arbitration Brief Generator

Each agent performs a defined task and exchanges structured information with the next stage of the workflow.

### 2. 🔒 Private Caucus Interviews

Before joint mediation, each party participates in an independent AI-assisted interview.

The Caucus Interviewer extracts four important elements:

- **Position:** What the individual wants.
- **Interest:** Why the individual wants that outcome.
- **Minimum Acceptable Outcome:** The least acceptable settlement.
- **Emotional Needs:** Underlying concerns and expectations.

The interviews are isolated using individual party session tokens.

Private statements are processed by the Synthesis Analyst without exposing one party's raw statement to the other.

### 3. 🧠 Legal RAG System

The platform integrates Retrieval-Augmented Generation to provide relevant legal context during AI-assisted mediation.

Technology:

- LangChain
- FAISS
- Sentence Transformers
- Multilingual embeddings

The retrieval pipeline identifies relevant legal precedents based on dispute descriptions and party statements.

Retrieved information is used by the Synthesis Analyst, Joint Mediator, and Arbitration Brief Generator.

### 4. ⚖️ Intelligent Settlement Analysis

The Synthesis Analyst examines both parties' private statements to identify:

- Areas of disagreement.
- Common interests.
- Potential settlement opportunities.
- Relevant legal precedents.
- Possible settlement options.

It generates structured settlement proposals containing specific terms, timelines, and enforcement considerations.

### 5. 🤝 Real-Time Joint Mediation

After private interviews and synthesis, both parties enter a shared mediation session.

The Joint Mediator:

- Facilitates neutral conversations.
- Presents possible settlement options.
- Encourages constructive communication.
- Maintains conversational context.
- Monitors escalation signals.
- Detects when both parties agree on a settlement.

Real-time communication is implemented using FastAPI WebSockets.

### 6. 📄 Automated Agreement Generation

When both parties reach an agreement, the Agreement Drafter generates a structured settlement document.

The document can include:

- Party information.
- Dispute description.
- Agreed settlement terms.
- Payment schedules.
- Default clauses.
- Signature sections.

PDF generation is implemented using ReportLab.

The frontend supports digital signature capture using `react-signature-canvas`.

### 7. 🗣️ Multilingual Voice Interaction

Madhyastha AI supports voice-based interaction in ten Indian languages.

| Language | Code |
|---|---|
| English | en |
| Hindi | hi |
| Kannada | kn |
| Tamil | ta |
| Telugu | te |
| Marathi | mr |
| Bengali | bn |
| Gujarati | gu |
| Punjabi | pa |
| Malayalam | ml |

Speech-to-Text:
- Browser MediaRecorder.
- Python SpeechRecognition library.
- Google Speech Recognition.
- pydub and FFmpeg for audio processing.

Text-to-Speech:
- gTTS.
- Backend-generated MP3 audio.
- Browser audio playback.

Bhashini API integration is documented for multilingual language services.

### 8. 🚨 Intelligent Escalation Engine

If the AI Mediator detects persistent hostility, threats, absolute refusals, or an inability to reach an agreement, the system can trigger escalation.

The escalation workflow includes:

- Detection of escalation signals.
- Monitoring of mediation rounds.
- Human mediator escalation.
- AI-generated case summaries.
- Arbitration initiation when appropriate.

### 9. 🧑‍⚖️ Human Mediation and Arbitration

When AI-assisted mediation fails, the platform supports a human-mediated resolution pathway.

The arbitration module includes:

- Arbitration consent tracking.
- Arbitrator assignment.
- Specialization-based matching.
- Language-based matching.
- Workload-based assignment.
- Hearing scheduling.
- Arbitration award submission.
- Award PDF generation.

The Arbitration Brief Generator prepares structured case documentation for the assigned arbitrator.

### 10. 🏛️ Court Filing Support

If arbitration is unsuccessful or an award is not complied with, the platform supports preparation of court-related documentation.

Features include:

- Pre-filled petition PDF generation.
- Complete evidence bundle generation.
- Case history compilation.
- eCourts portal linking.

These features support documentation and workflow preparation rather than automatically filing a case in court.

### 11. 📊 AI-Based Dispute Prevention Engine

The project also includes a machine learning-based prevention component.

It uses LightGBM to estimate the risk of potential disputes from civic-event data.

The system incorporates event information associated with:

- RERA complaints.
- CPGRAMS escalations.
- Land registry events.
- CERSAI flags.

The prevention pipeline includes:

- Civic event ingestion.
- Feature extraction.
- Risk scoring.
- Dispute type prediction.
- Risk history tracking.
- Proactive notification workflow.

The trained model is documented as using 5,000 synthetic civic-event sequences and nine input features.

A WhatsApp notification endpoint is currently implemented as a mock workflow that logs messages rather than delivering live WhatsApp notifications.

---

## 🏗️ System Architecture

Madhyastha AI follows a modular architecture that integrates the prevention engine, AI mediation agents, legal knowledge retrieval, communication services, and escalation workflows.

```mermaid
flowchart TD
    A[Users / Disputing Parties] --> B[React Frontend]

    B --> C[FastAPI Backend]

    C --> D[Authentication & JWT]
    C --> E[Dispute Management]

    E --> F[Prevention Engine]
    E --> G[AI Mediation Pipeline]

    F --> H[Civic Event Ingestion]
    H --> I[LightGBM Risk Scoring]
    I --> J[Risk Assessment & Nudge]

    G --> K[Private Caucus Interviews]
    K --> L[Caucus Interviewer Agent]

    L --> M[Synthesis Analyst]
    M --> N[Legal RAG Retrieval]
    N --> O[FAISS Vector Database]

    M --> P[Joint Mediator Agent]
    P --> Q[WebSocket Communication]

    Q --> R{Agreement Reached?}

    R -->|Yes| S[Agreement Drafter]
    S --> T[PDF Agreement & Signatures]

    R -->|No| U[Human Mediation]

    U --> V{Resolved?}

    V -->|Yes| T
    V -->|No| W[Arbitration]

    W --> X[Arbitration Brief Generator]
    X --> Y[Arbitrator Review & Award]

    Y --> Z[Court Filing Support]

    C --> AA[SQLite / SQLAlchemy]
    C --> AB[SMTP Notifications]
    C --> AC[Speech Services]
```

---

## 🧠 Multi-Agent AI Architecture

One of the core components of Madhyastha AI is its specialized multi-agent architecture.

Instead of assigning the complete dispute resolution task to one LLM, the system distributes responsibilities across five agents.

### Agent 1: Caucus Interviewer

**Purpose:** Understand each party independently.

Responsibilities:

- Conduct private one-to-one conversations.
- Ask structured, open-ended questions.
- Understand individual positions and interests.
- Identify minimum acceptable outcomes.
- Extract emotional concerns.
- Generate structured party statements.

Output:

```json
{
  "position": "What the party wants",
  "interest": "Why the party wants it",
  "min_acceptable": "Minimum acceptable outcome",
  "emotional_need": "Underlying concern"
}
```

### Agent 2: Synthesis Analyst

**Purpose:** Identify common ground between both parties.

Responsibilities:

- Analyze both private statements.
- Identify conflict areas.
- Identify overlapping interests.
- Retrieve relevant legal precedents.
- Generate multiple settlement options.
- Recommend an opening for joint mediation.

Output includes:

- Conflict zones.
- Overlap zones.
- Settlement proposals.
- Relevant legal references.
- Recommended opening statement.

### Agent 3: Joint Mediator

**Purpose:** Facilitate neutral real-time negotiation.

Responsibilities:

- Conduct shared mediation conversations.
- Maintain neutrality.
- Present settlement proposals.
- Monitor escalation signals.
- Prevent disclosure of confidential caucus information.
- Detect settlement agreement.

Important system signals:

```text
AGREEMENT_REACHED:{option_id}

ESCALATE_TO_HUMAN
```

### Agent 4: Agreement Drafter

**Purpose:** Generate structured settlement documentation.

Responsibilities:

- Convert agreed settlement terms into structured clauses.
- Generate payment schedules.
- Include default provisions.
- Prepare signature sections.
- Generate PDF documents using ReportLab.

### Agent 5: Arbitration Brief Generator

**Purpose:** Prepare case documentation for human arbitrators.

Responsibilities:

- Summarize dispute details.
- Compile party statements.
- Prepare mediation history.
- Organize supporting evidence.
- Retrieve relevant precedents.
- Generate suggested award options.
- Produce an arbitration brief PDF.

---

## 🔍 Legal RAG Pipeline

The legal knowledge retrieval system helps ground AI-generated mediation responses in relevant legal information.

### RAG Architecture

```mermaid
flowchart TD
    A[Dispute Description] --> B[Text Preprocessing]

    B --> C[Multilingual Sentence Embeddings]

    C --> D[FAISS Vector Search]

    D --> E[MMR Retrieval]

    E --> F[Top Relevant Legal Precedents]

    F --> G[LLM Context Construction]

    G --> H[Synthesis Analyst]
    G --> I[Joint Mediator]
    G --> J[Arbitration Brief Generator]

    H --> K[Context-Aware Output]
    I --> K
    J --> K
```

### Technical Components

| Component | Technology |
|---|---|
| RAG Framework | LangChain |
| Vector Database | FAISS |
| Embedding Model | paraphrase-multilingual-MiniLM-L12-v2 |
| Retrieval Strategy | Maximum Marginal Relevance (MMR) |
| LLM | Groq-hosted Llama |
| Knowledge Sources | Indian Kanoon and curated legal cases |

### Retrieval Workflow

1. Receive the dispute description and relevant party statements.
2. Convert the text into multilingual embeddings.
3. Search the FAISS vector index.
4. Retrieve relevant and diverse legal precedents.
5. Pass retrieved context to the appropriate AI agent.
6. Generate context-aware mediation or case documentation.

The repository documents an Indian Kanoon-derived dataset and curated demonstration cases. The quality and coverage of retrieved legal information depend on the underlying indexed data.

---

## 📈 Machine Learning: Dispute Prevention Engine

The prevention engine introduces a proactive approach to dispute management.

Rather than waiting for a dispute to enter the mediation system, it analyzes civic-event sequences to estimate potential dispute risk.

### ML Workflow

```mermaid
flowchart TD
    A[Civic Event Data] --> B[Data Ingestion]

    B --> C[Feature Engineering]

    C --> D[LightGBM Classifier]

    D --> E[Dispute Risk Score]

    E --> F{Risk Above Threshold?}

    F -->|Yes| G[Generate Proactive Nudge]
    F -->|No| H[Continue Monitoring]

    G --> I[Notification Workflow]

    I --> J[Risk History]
```

### Model Details

| Parameter | Description |
|---|---|
| Algorithm | LightGBM |
| Task | Binary classification |
| Input Features | 9 |
| Training Samples | 5,000 synthetic sequences |
| Evaluation Metric | ROC-AUC |
| Documented ROC-AUC | 1.0 |
| Risk Score | 0–100 |
| Nudge Threshold | 72 |

The reported ROC-AUC of 1.0 is based on the documented experimental setup using synthetic training data. It should not be interpreted as demonstrated real-world predictive accuracy.

---

## 🔄 End-to-End Dispute Resolution Workflow

The system supports a structured escalation process.

| Stage | Process | Responsible Component |
|---|---|---|
| 1 | Proactive dispute risk assessment | LightGBM |
| 2 | Dispute registration | Backend |
| 3 | Private interviews | Caucus Interviewer |
| 4 | Common-ground identification | Synthesis Analyst |
| 5 | Legal context retrieval | RAG Pipeline |
| 6 | Joint negotiation | Joint Mediator |
| 7 | Settlement documentation | Agreement Drafter |
| 8 | Human mediation | Human Mediator |
| 9 | Arbitration | Arbitrator |
| 10 | Court documentation | Court Filing Module |

### Supported Dispute Categories

- Property boundary disputes.
- Property ownership disputes.
- Rental and tenancy disputes.
- Money and loan disputes.
- Contract breaches.
- Employment disputes.
- Consumer disputes.
- Family inheritance disputes.
- Neighbourhood disputes.
- Other civil disputes.

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18 |
| Build Tool | Vite |
| Styling | Vanilla CSS |
| Animations | Framer Motion |
| Icons | Lucide React |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Database | SQLite |
| ORM | SQLAlchemy |
| Authentication | JWT |
| LLM Integration | Groq API |
| Language Model | Llama 3.1 / configured Groq model |
| RAG Framework | LangChain |
| Vector Search | FAISS |
| Embeddings | Sentence Transformers |
| ML Model | LightGBM |
| Speech Recognition | Google Speech Recognition |
| Text-to-Speech | gTTS |
| Translation Integration | Bhashini API |
| PDF Generation | ReportLab |
| Real-Time Communication | WebSockets |
| Email Notifications | SMTP |
| Digital Signatures | react-signature-canvas |

The Groq model is configurable through environment variables. The repository README specifies `llama-3.1-8b-instant`; the project specification also documents an earlier Llama 3 70B configuration.

---

## 📂 Project Structure

The repository contains separate backend and frontend applications.

```text
Madhyastha_AI/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   │
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   ├── middleware.py
│   │   │   └── websocket_manager.py
│   │   │
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   │
│   │   ├── api/
│   │   │   └── routes/
│   │   │
│   │   ├── agents/
│   │   │   ├── caucus_interviewer.py
│   │   │   ├── synthesis_analyst.py
│   │   │   ├── joint_mediator.py
│   │   │   ├── agreement_drafter.py
│   │   │   └── arbitration_brief.py
│   │   │
│   │   ├── rag/
│   │   ├── services/
│   │   ├── prompts/
│   │   ├── ml/
│   │   ├── data/
│   │   ├── tests/
│   │   ├── requirements.txt
│   │   └── .env.example
│   │
│   └── run.sh
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── App.jsx
│   │
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
├── Project_Summary.md
├── run.py
├── .gitignore
└── README.md
```

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js 18+
- npm
- FFmpeg
- Groq API key
- SMTP account for email notifications

### 1. Clone the Repository

```bash
git clone https://github.com/ShivakumarSindolli/Madhyastha_AI.git

cd Madhyastha_AI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
# Groq Configuration
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-8b-instant

# Authentication
JWT_SECRET_KEY=your_secure_secret_key
JWT_ALGORITHM=HS256
JWT_EXPIRE_HOURS=72

# SMTP Configuration
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_gmail_app_password
SMTP_FROM_NAME=Madhyastha AI
```

For the complete configuration, refer to `backend/.env.example` and the backend configuration module.

Never commit API keys, SMTP credentials, or JWT secrets to GitHub.

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

### 5. Start the Application

Return to the project root directory.

Run the provided startup script:

```bash
python run.py
```

This starts the frontend and backend services.

### 6. Access the Application

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 |
| Swagger Documentation | http://localhost:8000/docs |
| ReDoc | http://localhost:8000/redoc |

---

## 🔌 API Overview

The FastAPI backend provides REST endpoints and WebSocket communication.

| Module | Endpoint | Purpose |
|---|---|---|
| Disputes | `POST /dispute/register` | Register a dispute |
| Disputes | `GET /dispute/{id}/status` | Retrieve dispute status |
| Caucus | `POST /caucus/chat` | Private AI interview |
| Caucus | `POST /caucus/submit-statement` | Submit party statement |
| Session | `GET /session/{id}` | Retrieve mediation session |
| WebSocket | `/ws/session/{id}` | Real-time mediation |
| Agreement | `POST /agreement/{id}/generate` | Generate settlement document |
| Agreement | `POST /agreement/{id}/sign` | Submit digital signature |
| Escalation | `POST /escalate/{id}/human` | Human mediation escalation |
| Arbitration | `POST /escalate/{id}/arbitration` | Initiate arbitration |
| Risk | `POST /risk/score` | Calculate dispute risk |
| Civic Events | `POST /civic/ingest` | Ingest civic events |
| Voice | `POST /tts` | Text-to-Speech |
| Voice | `POST /stt` | Speech-to-Text |
| Court | `GET /court/{id}/petition` | Generate petition PDF |

For complete API details, run the backend and visit:

http://localhost:8000/docs

---

## 🔐 Security and Privacy Considerations

Madhyastha AI incorporates several security-oriented design considerations.

- JWT-based authentication.
- Separate session tokens for individual parties.
- Private caucus data isolation.
- Role-based access to dispute workflows.
- SMTP-based notification delivery.
- Controlled information sharing between AI agents.

The Joint Mediator receives synthesized settlement information rather than directly exposing the other party's raw private interview.

Production deployment should additionally include independent security audits, encryption at rest, secure secret management, access-control testing, data retention policies, and legal compliance review.

---

## ⚖️ Legal and Ethical Considerations

The platform is designed with reference to:

- Mediation Act, 2023.
- Arbitration and Conciliation Act, 1996.
- Code of Civil Procedure, 1908.

Important considerations:

- AI-generated legal content must be independently reviewed.
- AI mediation is not a replacement for a qualified human mediator.
- Arbitration requires appropriate consent and legal procedures.
- The legal validity and enforceability of agreements depend on applicable law and procedural requirements.
- The platform is an independent technical prototype, not an official government-authorized service.
- It does not replace legal advice from qualified advocates.

---

## 🔮 Future Improvements

- Live WhatsApp Business API integration.
- DigiLocker integration for secure document management.
- Aadhaar e-Sign integration, subject to authorization and compliance.
- Production-grade PostgreSQL deployment.
- Improved real-world dispute prediction datasets.
- Enhanced legal precedent verification and citation.
- Video-based mediation sessions.
- Advanced multilingual translation workflows.
- Improved security and privacy auditing.
- Integration with verified government and judicial services where authorized.

---

## 👨‍💻 Author

**Shivakumar Sindolli**

Computer Science & Engineering

- GitHub: [@ShivakumarSindolli](https://github.com/ShivakumarSindolli)
- Portfolio: [Personal Portfolio](https://shivakumarsportfolio.vercel.app/)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a star!

<p align="center">
  <strong>Making Dispute Resolution More Accessible Through AI and Technology ⚖️</strong>
</p>
