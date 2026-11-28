# HDFC AI Assistant

An AI-powered banking portal that combines a **fine-tuned language model**, **retrieval-augmented generation (RAG)** and **authenticated database queries** to handle banking conversations and customer self-service workflows in one chat interface.

> **Academic demonstration project.** It uses sample data and demonstration-labelled knowledge. It is not affiliated with HDFC Bank and must not be used for real financial decisions or real customer banking activity.

![Home Page](screenshots/home-page.png)

> 📸 **TODO – screenshot `home-page.png`**
> Capture the landing page of the running app (logged out), full browser width, no browser bookmarks bar visible. Save as `screenshots/home-page.png`.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [System Architecture](#3-system-architecture)
4. [Chatbot Conversation Flow](#4-chatbot-conversation-flow)
5. [Tech Stack](#5-tech-stack)
6. [Folder Structure](#6-folder-structure)
7. [Installation](#7-installation)
8. [How to Run](#8-how-to-run)
9. [Usage Examples](#9-usage-examples)
10. [API Overview](#10-api-overview)
11. [Security and Responsible Use](#11-security-and-responsible-use)
12. [Known Limitations](#12-known-limitations)
13. [Future Improvements](#13-future-improvements)
14. [Contributors](#14-contributors)

---

## 1. Project Overview

Banking customers ask very different kinds of questions: general finance questions, questions about bank documents and policies, and questions about their own accounts and transactions. These draw on different data sources and should not all be answered by one unrestricted language model.

This project routes each message to the most appropriate workflow:

| Need | Workflow |
| --- | --- |
| General banking questions | Language-model answer generation |
| Questions about banking documents | RAG over a knowledge base |
| Personal account / transaction questions | Authenticated backend database queries |
| Questions needing both | Combined database + RAG workflow |
| Unsupported topics | Controlled out-of-scope response |

**Key design principle:** the language model is never the access-control layer. It classifies intent and writes answers, but customer data is only fetched by authenticated backend services using the signed-in user's identity.

---

## 2. Features

### Banking dashboard
- Customer and administrator views
- Account and transaction summaries
- Customer profile information
- Admin views for customers, accounts and transactions

### AI banking assistant
- Natural-language banking queries
- Intent classification and task routing
- General banking Q&A
- Answers grounded in retrieved documents or database results where applicable

### Fine-tuned language model
- Fine-tuned Qwen-based model (QLoRA / LoRA) for intent prediction and answer generation
- Served through a separate model inference API configured via environment variables

### Retrieval-augmented generation (RAG)
- Knowledge documents are cleaned, chunked and embedded
- Hybrid retrieval: BM25 keyword search + pgvector semantic search
- Rankings merged with Reciprocal Rank Fusion (RRF)
- Evidence checks, with a controlled abstention response when evidence is insufficient

### Customer database retrieval
- Account listing and balances
- Transaction summaries and recent transactions
- Failed and pending transactions

### Authentication and access control
- Login, registration and logout
- Password hashing and verification
- Session tokens in HTTP-only cookies, revocable on logout
- Role-based authorization for admin routes

![Dashboard](screenshots/dashboard.png)

> 📸 **TODO – screenshot `dashboard.png`**
> Log in as a customer and capture the dashboard showing account summary and recent transactions. Use demo/sample data only. Save as `screenshots/dashboard.png`.

---

## 3. System Architecture

```mermaid
flowchart LR
    USER(["Customer / Administrator"])
    FE["Web Frontend<br/>HTML, CSS, JavaScript"]
    API["FastAPI Backend<br/>auth, routing, orchestration"]
    MODEL{{"Fine-tuned Qwen Model API<br/>intent prediction + answer generation"}}
    DB[("Neon PostgreSQL<br/>customer records + RAG knowledge via pgvector")]

    USER -->|"sign in and ask"| FE
    FE <-->|"HTTPS / JSON"| API
    API <-->|"classify intent, generate answers"| MODEL
    API <-->|"authenticated queries, knowledge search"| DB
```

### Detailed application workflow

```mermaid
flowchart TD
    U(["User"]) --> FE["Frontend"]
    FE -->|"session cookie + question"| AUTH["Authentication and Session Service"]
    AUTH -->|"validate session"| SESS[("Users and sessions")]
    AUTH --> CHAT["Chat API"]
    CHAT --> ROUTER{"Intent Router"}
    ROUTER <-->|"predict intent"| MODEL["Fine-tuned Qwen Model API"]

    ROUTER -->|"LLM_ONLY"| GENERAL["General Answer Workflow"]
    ROUTER -->|"RAG"| RAGWF["Knowledge Retrieval Workflow"]
    ROUTER -->|"SQL"| SQLSVC["Authenticated SQL Service"]
    ROUTER -->|"SQL_RAG"| COMBINED["Combined SQL + RAG Workflow"]
    ROUTER -->|"OUT_OF_SCOPE"| FALLBACK["Controlled out-of-scope response"]

    GENERAL --> GEN["Answer generation (Qwen)"]
    RAGWF --> HYBRID["Hybrid Retriever<br/>BM25 + pgvector + RRF"]
    HYBRID <--> KB[("Knowledge chunks + embeddings")]
    HYBRID --> EVID{"Enough evidence?"}
    EVID -->|"Yes"| GEN
    EVID -->|"No"| ABSTAIN["Controlled abstention response"]
    SQLSVC <--> CUST[("Customer accounts and transactions")]
    COMBINED --> HYBRID
    COMBINED --> SQLSVC
    COMBINED --> GEN

    GEN --> RESULT["Final chat response"]
    SQLSVC --> RESULT
    FALLBACK --> RESULT
    ABSTAIN --> RESULT
    RESULT --> FE
```

### Knowledge-base preparation and retrieval

```mermaid
flowchart LR
    subgraph OFFLINE["Offline: knowledge preparation"]
        direction TB
        SRC["Source documents"] --> AUDIT["Audit"]
        AUDIT --> CLEAN["Clean and deduplicate"]
        CLEAN --> CHUNK["Chunking"]
        CHUNK --> EMBED["Embedding generation"]
    end

    KB[("Neon PostgreSQL<br/>chunks, metadata, pgvector embeddings")]

    subgraph ONLINE["Online: per knowledge question"]
        direction TB
        Q["User question"] --> BM25["BM25 keyword search"]
        Q --> VEC["Vector similarity search"]
        BM25 --> RRF["Reciprocal Rank Fusion"]
        VEC --> RRF
        RRF --> CHECK{"Evidence check"}
        CHECK -->|"Adequate"| PASS["Passages + source metadata"]
        CHECK -->|"Not adequate"| ABS["Abstain"]
    end

    OFFLINE --> KB
    KB --> ONLINE
```

---

## 4. Chatbot Conversation Flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant API as FastAPI Backend
    participant LLM as Qwen Model API
    participant DB as Neon PostgreSQL

    User->>FE: Types a question
    FE->>API: POST /api/chat (session cookie)
    API->>API: Validate session, resolve user
    API->>LLM: Predict intent
    LLM-->>API: LLM_ONLY / RAG / SQL / SQL_RAG / OUT_OF_SCOPE

    alt RAG or SQL_RAG
        API->>DB: Hybrid search (BM25 + pgvector)
        DB-->>API: Ranked passages
    end
    alt SQL or SQL_RAG
        API->>DB: Query for the authenticated user only
        DB-->>API: Accounts / transactions
    end
    alt Answer needs generation
        API->>LLM: Prompt with retrieved context
        LLM-->>API: Generated answer
    end

    API-->>FE: Final response
    FE-->>User: Displays answer
```

### Intent routing

| Intent | Example question | What happens |
| --- | --- | --- |
| `LLM_ONLY` | "What is compound interest?" | Model answers directly |
| `RAG` | "What does the knowledge base say about this policy?" | Retrieve passages, check evidence, generate answer (or abstain) |
| `SQL` | "What is my account balance?" | Authenticated database query |
| `SQL_RAG` | "Show my failed transactions and explain the related policy." | Database result + retrieved policy context |
| `OUT_OF_SCOPE` | "What is the weather today?" | Controlled fallback response |

![Chat Interface](screenshots/chat-ui.png)

> 📸 **TODO – screenshot `chat-ui.png`**
> Open the chat assistant after logging in and capture the full chat window with the input box visible and at least one question and answer in the conversation. Save as `screenshots/chat-ui.png`.

---

## 5. Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend API | Python, FastAPI |
| Database access | SQLAlchemy |
| Database | Neon PostgreSQL |
| Vector storage and search | pgvector extension |
| AI model | Fine-tuned Qwen-based model (QLoRA / LoRA adapters) |
| RAG embeddings | `BAAI/bge-small-en-v1.5` |
| Retrieval | BM25, vector search, Reciprocal Rank Fusion |
| Model hosting | Google Colab GPU + ngrok tunnel *(development / demo)* |
| Web hosting | Render |

---

## 6. Folder Structure

```text
HDFC-AI-ASSISTANT/
├── backend/
│   ├── app/
│   │   ├── api/routes/       # Auth, chat, profile, transactions, admin
│   │   ├── core/             # Security and authentication dependencies
│   │   ├── database/         # Database connection and models
│   │   ├── schemas/          # Request / response schemas
│   │   └── services/         # Chat orchestration, routing, SQL, model, RAG
│   ├── models/               # Fine-tuned adapter artifacts (if included)
│   ├── rag/                  # RAG data, ingestion, retrieval, evaluation
│   ├── tests/                # Backend tests
│   └── requirements.txt
├── database/
│   ├── migrations/
│   ├── seed/
│   └── schema.sql
├── frontend/
│   ├── index.html
│   └── style.css
├── docs/                     # Project documentation
├── shared/                   # Shared resources
├── screenshots/              # README images
├── .env.example
├── .gitignore
└── README.md
```

> ✏️ **TODO – verify this tree.** I could see your top-level folders (`backend`, `database`, `docs`, `frontend`, `shared`) but the sub-folders above follow the standard layout for this project. Run `tree -L 3 -I "node_modules|.venv|__pycache__"` in your repo and correct anything that differs. Delete this note when done.

---

## 7. Installation

### Prerequisites

- Python 3.10+ (use the version supported by `backend/requirements.txt`)
- Git
- A [Neon](https://neon.tech) PostgreSQL database with the `pgvector` extension enabled
- Access to the model inference API (URL and token) for AI chat features

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/rupak-verma/HDFC-AI-ASSISTANT.git
cd HDFC-AI-ASSISTANT
```

**2. Create and activate a virtual environment**

Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r backend/requirements.txt
```

**4. Configure environment variables**

```bash
cp .env.example .env
```

Then edit `.env`:

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | Neon PostgreSQL connection string *(confirm the exact name in `.env.example`)* |
| `MODEL_API_URL` | Base URL of the model inference API |
| `MODEL_API_TOKEN` | Bearer token for the model inference API |

> ⚠️ Never commit `.env`, API tokens or database passwords.

**5. Prepare the database**

1. Enable the extension in Neon: `CREATE EXTENSION IF NOT EXISTS vector;`
2. Apply the schema: `database/schema.sql` (and anything in `database/migrations/`).
3. Load sample data from `database/seed/`.
4. Ingest the RAG knowledge base (scripts in `backend/rag/`). The embedding model used for ingestion must match the one used at query time.

> ✏️ **TODO – add exact commands** for steps 2–4 (for example `psql "$DATABASE_URL" -f database/schema.sql` and your ingestion script name).

---

## 8. How to Run

From the `backend` directory:

```bash
cd backend
uvicorn app.main:app --reload
```

Then open:

| URL | Purpose |
| --- | --- |
| `http://127.0.0.1:8000` | Application (frontend served by FastAPI in local setup) |
| `http://127.0.0.1:8000/docs` | Interactive API docs (Swagger UI) |

> **AI features need the model API.** The chatbot calls the separately hosted Qwen inference service at `MODEL_API_URL`. If that service (for example a Colab session behind ngrok) is not running, the dashboard still works but chat answers will fail.

![Running Server](screenshots/server-running.png)

> 📸 **TODO – screenshot `server-running.png`**
> Capture your terminal after running `uvicorn`, showing the "Uvicorn running on http://127.0.0.1:8000" and "Application startup complete" lines. Save as `screenshots/server-running.png`.

---

## 9. Usage Examples

Log in with a **demo** account, open the assistant, and try the following.

### General banking question → `LLM_ONLY`

> **You:** What is compound interest?
> **Assistant:** *(general explanation generated by the model)*

![General Banking Q&A](screenshots/01-general-banking-knowledge.png)

> 📸 **TODO – `01-general-banking-knowledge.png`**
> Ask "What is compound interest?" and capture the question plus the full answer in the chat window.

### Knowledge-base question → `RAG`

> **You:** *(ask a question covered by your knowledge documents, e.g. about a fee, charge or policy)*
> **Assistant:** *(answer grounded in retrieved passages)*

![RAG Retrieval](screenshots/02-rag-document-retrieval.png)

> 📸 **TODO – `02-rag-document-retrieval.png`**
> Ask a question you know is in the knowledge base and capture the answer. If the UI shows sources or citations, make sure they are visible.

### Personal account question → `SQL`

> **You:** What is my account balance?
> **Assistant:** *(balance for the signed-in user only)*

![Customer Database Retrieval](screenshots/03-customer-database-retrieval.png)

> 📸 **TODO – `03-customer-database-retrieval.png`**
> Logged in as the demo customer, ask "What is my account balance?" or "Show my recent transactions" and capture the reply. Use sample data only.

### Combined question → `SQL_RAG`

> **You:** Show my failed transactions and explain the related policy.
> **Assistant:** *(failed transactions from the database plus policy context from the knowledge base)*

### Unsupported or unanswerable question → abstention / out of scope

> **You:** What is the weather today?
> **Assistant:** *(controlled response saying this is outside what it can help with)*

![Abstention Example](screenshots/04-abstention.png)

> 📸 **TODO – `04-abstention.png`**
> Ask an off-topic question (such as the weather) or one the knowledge base cannot answer, and capture the polite refusal / abstention message.

---

## 10. API Overview

| Route prefix | Purpose |
| --- | --- |
| `/api/auth` | Login, registration and logout |
| `/api/chat` | Authenticated chatbot requests |
| `/api/profile` | Current user's profile |
| `/api/transactions` | Current user's accounts and transactions |
| `/api/admin` | Role-protected administrative data |

Full interactive documentation is available at `/docs` when the backend is running.

---

## 11. Security and Responsible Use

- Customer-specific queries are resolved from the authenticated user identity in the backend, never from model output.
- Admin endpoints use role-based authorization.
- Session tokens are stored in HTTP-only cookies and session records can be revoked.
- Secrets are supplied via environment variables and excluded from Git.
- The RAG knowledge base contains demonstration-labelled content, not verified HDFC Bank policy.
- Use only demo accounts and non-sensitive sample data in recordings and screenshots.

---

## 12. Known Limitations

- The model inference service depends on a separately hosted GPU runtime and tunnel, so AI features can be unavailable when it is offline.
- The knowledge base is demonstration data, not current official policy.
- The retrieval evaluation set is small and has not been independently human-reviewed.
- Personal-data abstention needs more testing; authenticated backend authorization remains the primary safeguard.

---

## 13. Future Improvements

- Improve RAG retrieval quality and expand the independently reviewed evaluation set
- Strengthen tests for personal-data and unsupported-query abstention
- Move model serving to a stable, monitored host with health checks and fallback behaviour
- Add automated end-to-end tests covering authentication, routing, retrieval and answer generation
- Add source-level traceability and freshness checks for knowledge documents
- Add streaming responses and conversation history in the chat UI
- Add multilingual support (e.g. Hindi) and voice input
- Measure and publish latency and cost per workflow
- Add Docker and CI/CD configuration for one-command setup and deployment

---

## 14. Contributors

| Name | GitHub |
| --- | --- |
| Rupak Verma | [@rupak-verma](https://github.com/rupak-verma) |

> ✏️ **TODO** – add any other teammates and roles.
