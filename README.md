<p align="center">
  <img src="assets/banner.svg" alt="ENICar Support AI Studio Banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11"/>
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
  <img src="https://img.shields.io/badge/ChromaDB-RAG%20%2B%20Mem0-38BDF8?style=for-the-badge" alt="ChromaDB"/>
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Author-Oussama%20Mejri%20(ENICarthage)-0EA5E9?style=for-the-badge" alt="ENICarthage"/>
</p>

# ENICar Support AI Studio

An AI-powered **Customer Support Copilot** combining **FastAPI**, **Streamlit**, **LangChain** agents with tool calling, **Groq** LLMs, **ChromaDB** RAG over banking policies, **Mem0** customer/company memory, **SQLite** persistence, and **Docker / GitHub Actions** deployment workflows.

Developed and maintained by **Oussama Mejri**, engineering student at **ENICarthage** (*École Nationale d'Ingénieurs de Carthage*).

---

## Project Snapshot

| Area | Details |
|---|---|
| Domain | AI customer support automation (Banking FAQ & Policy Support) |
| Primary User | Support agent reviewing and approving AI-generated ticket replies |
| Backend API | FastAPI (`main.py`, `customer_support_agent/api/`) |
| Dashboard & Charts | Streamlit (`app.py`, `.streamlit/config.toml`) |
| LLM Orchestration | LangChain agent with backend tool calling |
| LLM Provider | Groq via `langchain-groq` |
| RAG Store | ChromaDB persistent collection (`knowledge_base/`) |
| Memory Layer | Mem0 (`customer` and `company` memory scopes) |
| Relational Store | SQLite (`customers`, `tickets`, `drafts`) |
| Deployment | Docker, Docker Compose, GitHub Actions, AWS EC2 guide |

---

## High-Level Architecture

```mermaid
flowchart TD
    Agent[Support Agent] --> UI[Streamlit Studio Dashboard]
    UI --> API[FastAPI Backend]

    API --> TicketRouter[Ticket Router]
    API --> DraftRouter[Draft Router]
    API --> KnowledgeRouter[Knowledge Router]
    API --> MemoryRouter[Memory Router]

    TicketRouter --> SQLite[(SQLite Database)]
    DraftRouter --> SQLite

    TicketRouter --> DraftService[Draft Service]
    DraftService --> Copilot[Support Copilot Service]

    Copilot --> Memory[Customer & Company Memory]
    Copilot --> RAG[ChromaDB Knowledge Base]
    Copilot --> Tools[Support Tools]
    Copilot --> LLM[Groq LLM via LangChain Agent]

    Memory --> ChromaMem[(Chroma Memory Store)]
    RAG --> ChromaRag[(Chroma RAG Store)]
    Tools --> SQLite

    LLM --> Draft[Draft Reply + Context Trace]
    Draft --> SQLite
    UI --> Review[Human Review: Edit, Accept, Discard]
    Review --> Memory
```

---

## Complete Request Flow

```mermaid
sequenceDiagram
    actor A as Support Agent
    participant UI as Streamlit Dashboard
    participant API as FastAPI
    participant DB as SQLite
    participant DS as DraftService
    participant CP as SupportCopilot
    participant KB as Chroma RAG
    participant MEM as Mem0 Memory
    participant TOOL as Backend Tools
    participant LLM as Groq LLM

    A->>UI: Create ticket
    UI->>API: POST /api/tickets
    API->>DB: create_or_get customer & ticket
    API->>DS: background draft generation
    DS->>CP: generate_draft(ticket, customer)
    CP->>MEM: search customer & company memory
    CP->>KB: search banking policy chunks
    CP->>TOOL: lookup plan tier & open ticket load
    CP->>LLM: synthesize grounded reply
    LLM-->>CP: draft response
    CP-->>DS: draft + context_used
    DS->>DB: save draft
    UI->>API: GET /api/drafts/{ticket_id}
    API-->>UI: draft + context trace
    A->>UI: review, edit & accept draft
    UI->>API: PATCH /api/drafts/{draft_id}
    API->>DB: mark draft accepted & ticket resolved
    API->>MEM: store accepted resolution in memory
```

---

## Core Features

- **Ticket & Draft Lifecycle**: Create/list tickets, auto-generate replies in the background, manually regenerate, edit, accept, or discard drafts.
- **Dual-Scope Memory (`Mem0`)**: Tracks both **customer-specific** past resolutions and **company-level** operational context.
- **Policy-Grounded RAG (`ChromaDB`)**: Ingests Markdown documents from `knowledge_base/` (`saving-account-rule.md`, `banking-kyc-and-account-update-rules.md`, `banking-charges-and-minimum-balance.md`, `banking-atm-cash-withdrawal-faq.md`).
- **Backend Tool Calling**: Structured lookups (`lookup_customer_plan`, `lookup_open_ticket_load`) prevent LLM guessing of SLA tiers or ticket load.
- **Context Traceability & Visual Analytics**: Custom dark-themed Streamlit dashboard showing ticket KPIs, status/priority distributions, context signal bar charts, memory hits, KB hits, and tool outputs.
- **Containerized & CI/CD Ready**: Includes `Dockerfile`, `docker-compose.yml`, and `.github/workflows/` (`ci.yml` & `deploy-ec2.yml`).

---

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/tickets` | Create ticket and optionally auto-generate draft |
| `GET` | `/api/tickets` | List all tickets |
| `GET` | `/api/tickets/{ticket_id}` | Retrieve a single ticket |
| `POST` | `/api/tickets/{ticket_id}/generate-draft` | Manually generate a draft |
| `GET` | `/api/drafts/{ticket_id}` | Fetch latest draft for a ticket |
| `PATCH` | `/api/drafts/{draft_id}` | Update draft content or status (`accepted` / `discarded`) |
| `POST` | `/api/knowledge/ingest` | Ingest `knowledge_base/` into ChromaDB |
| `GET` | `/api/customers/{customer_id}/memories` | List customer memories |
| `GET` | `/api/customers/{customer_id}/memory-search` | Search customer & company memory |

---

## Repository Structure

```text
enicar-support-ai-studio/
├── .github/workflows/            # CI & EC2 deployment workflows
├── .streamlit/config.toml        # Custom dark Streamlit theme
├── assets/banner.svg             # Project header banner
├── customer_support_agent/
│   ├── api/                      # FastAPI factory, DI & routers
│   ├── core/                     # Pydantic settings & configuration
│   ├── integrations/             # ChromaDB RAG, Mem0 memory & agent tools
│   ├── repositories/sqlite/      # SQLite persistence layer
│   ├── schemas/                  # Pydantic API schemas
│   └── services/                 # Copilot, draft & knowledge services
├── docs/                         # Mermaid sources & EC2 deployment guide
├── knowledge_base/               # Banking FAQ & policy Markdown files
├── notebooks/                    # Experimentation notebook
├── tests/                        # Pytest suite
├── app.py                        # Streamlit Studio UI
├── main.py                       # FastAPI entrypoint
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── LICENSE                       # MIT License (Oussama Mejri)
```

---

## Local Setup

### Prerequisites

- Python `3.11` & [`uv`](https://docs.astral.sh/uv/)
- Groq API key (`GROQ_API_KEY`)
- Embedding provider key (`GOOGLE_API_KEY` or `OPENAI_API_KEY`)

### Environment Variables

Create `.env` in the project root:

```env
GROQ_API_KEY=your_groq_key
GROQ_MODEL=llama-3.1-8b-instant
LLM_TEMPERATURE=0.2

GOOGLE_API_KEY=your_google_key
GOOGLE_EMBEDDING_MODEL=gemini-embedding-001

API_HOST=0.0.0.0
API_PORT=8000
```

### Run Locally with `uv`

```bash
git clone https://github.com/oussama-mejri007/enicar-support-ai-studio.git
cd enicar-support-ai-studio

uv sync
uv run python main.py
```

In a second terminal:

```bash
uv run streamlit run app.py
```

- FastAPI: `http://localhost:8000` (Swagger: `http://localhost:8000/docs`)
- Streamlit Studio: `http://localhost:8501`

### Run with Docker Compose

```bash
docker compose up -d --build
```

---

## Diagrams & Documentation

- Downloadable Mermaid diagrams are available in [`docs/diagrams/`](docs/diagrams/README.md).
- Detailed technical report: [PROJECT_REPORT.md](PROJECT_REPORT.md)
- EC2 deployment guide: [docs/EC2_deployment_flow.md](docs/EC2_deployment_flow.md)

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 **Oussama Mejri (ENICarthage)**

---

## Author

**Oussama Mejri**  
Engineering Student at **ENICarthage** (*École Nationale d'Ingénieurs de Carthage*)  
- GitHub: [@oussama-mejri007](https://github.com/oussama-mejri007)  
- Email: [mejri3954@gmail.com](mailto:mejri3954@gmail.com)
