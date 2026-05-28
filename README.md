# rag-chatbot-pipeline

An enterprise-grade Retrieval-Augmented Generation (RAG) pipeline powering a business-facing chatbot, built with a security-first approach using OWASP LLM Top 10 and MITRE ATLAS threat modeling.

> Built by [Sebastian Uribe](https://www.linkedin.com/in/s1uribe/) — MIS student at George Mason University

---

## What This Is

Most AI chatbots hallucinate. This one does not — because it only answers from a curated, indexed knowledge base using vector similarity search before a single token hits the LLM.

This project simulates a production RAG pipeline an enterprise company would use to power a customer-facing support chatbot. Every stage of the pipeline is documented, visualized, and mapped to real security threats.

---

## Live Demo

> Coming soon — deploying to Vercel (frontend) and Railway (backend)

---

## Features

**RAG Pipeline**
- In-browser vector database with cosine similarity search over TF-IDF document vectors
- 10 mock company knowledge base documents across HR, Products, Support, Security, Billing, Legal, and Technical categories
- Top-K retrieval with similarity scoring
- Grounded LLM responses via Claude Sonnet 4 — citations included in every answer

**Security Layer**
- Full OWASP LLM Top 10 threat model mapped to specific pipeline stages
- MITRE ATLAS adversarial ML tactic coverage (AML.TA0001 through AML.TA0007)
- Per-stage mitigation strategies documented and visualized

**Architecture Visualization**
- Live pipeline animation on every query (Query Intake to Output Validation)
- Clickable stage inspection showing threats and mitigations
- Vector DB dashboard with retrieval logs and similarity scores

---

## Architecture

```
User Query
    │
    ▼
┌─────────────────┐
│  Query Intake   │  Input sanitization, validation (OWASP LLM01)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Embedding     │  Query converted to vector representation
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Vector Retrieval│  Cosine similarity search, Top-K chunks returned
└────────┬────────┘   (prod: Pinecone / Weaviate / Chroma)
         │
         ▼
┌──────────────────────┐
│ Context Augmentation │  Retrieved chunks injected into system prompt
└────────┬─────────────┘
         │
         ▼
┌─────────────────┐
│ LLM Generation  │  Claude Sonnet 4 generates grounded response
└────────┬────────┘
         │
         ▼
┌──────────────────┐
│ Output Validation│  Response filtered, cited, and delivered
└──────────────────┘
```

---

## Security Model

### OWASP LLM Top 10 Coverage

| ID | Threat | Risk | Pipeline Stage | Status |
|----|--------|------|---------------|--------|
| LLM01 | Prompt Injection | Critical | Query Intake | Documented |
| LLM02 | Insecure Output Handling | High | Response Generation | Documented |
| LLM03 | Training Data Poisoning | High | Vector Database | Documented |
| LLM04 | Model Denial of Service | Medium | LLM API Layer | Documented |
| LLM05 | Supply Chain Vulnerabilities | High | Infrastructure | Documented |
| LLM06 | Sensitive Info Disclosure | Critical | Retrieval (RAG) | Documented |
| LLM07 | Insecure Plugin Design | Medium | Tool/Plugin Layer | Documented |
| LLM08 | Excessive Agency | High | LLM API Layer | Documented |
| LLM09 | Overreliance | Medium | Response Generation | Documented |
| LLM10 | Model Theft | Medium | LLM API Layer | Documented |

### MITRE ATLAS Coverage

| Tactic ID | Name | Technique |
|-----------|------|-----------|
| AML.TA0001 | Reconnaissance | Active Scanning of ML Services |
| AML.TA0004 | ML Model Access | ML Model Inference API Access |
| AML.TA0005 | ML Attack Staging | Develop Adversarial ML Attack Capabilities |
| AML.TA0006 | Exfiltration via ML | Exfiltration via Cyber Means (RAG Extraction) |
| AML.TA0007 | Impact | Erode ML Model Integrity via Poisoned RAG Docs |

Full threat model with mitigations: [docs/threat-model.md](docs/threat-model.md)

---

## Tech Stack

| Layer | Current (Simulation) | Production Target |
|-------|---------------------|-------------------|
| Frontend | React (JSX) | React + Vite |
| Vector DB | In-memory TF-IDF cosine similarity | Pinecone / Weaviate / Chroma |
| Embeddings | Term frequency vectors | text-embedding-3-large |
| LLM | Claude Sonnet 4 via Anthropic API | Claude Sonnet 4 |
| Backend API | None (direct browser calls) | FastAPI (Python) |
| Document Store | Hardcoded JS objects | S3 + metadata DB |
| Auth | None | OAuth 2.0 + API keys |
| Monitoring | None | Query audit log + observability dashboard |

---

## Project Structure

```
rag-chatbot-pipeline/
├── README.md
├── frontend/
│   └── EnterpriseRAG.jsx       # Main React application
├── backend/                    # FastAPI backend (Phase 3)
├── data/                       # Mock company documents
├── docs/
│   ├── architecture.md         # Pipeline design decisions
│   ├── threat-model.md         # OWASP LLM + MITRE ATLAS mapping
│   └── rag-design.md           # RAG strategy and retrieval design
└── .env.example                # Required environment variables
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- An Anthropic API key — get one at [console.anthropic.com](https://console.anthropic.com)

### Run Locally

```bash
git clone https://github.com/s1uribe/rag-chatbot-pipeline.git
cd rag-chatbot-pipeline/frontend
npm install
```

Create a `.env` file:
```
ANTHROPIC_API_KEY=your_key_here
```

```bash
npm run dev
```

---

## Roadmap

- [x] Phase 0 — Repo setup and structure
- [x] Phase 1 — Documentation and architecture diagrams
- [ ] Phase 2 — Production vector database (Chroma integration)
- [ ] Phase 3 — FastAPI backend with rate limiting and audit logging
- [ ] Phase 4 — Security hardening (input sanitization, PII detection, query logging)
- [ ] Phase 5 — Expanded knowledge base with adversarial testing
- [ ] Phase 6 — Observability dashboard (query volume, flagged inputs, retrieval analytics)
- [ ] Phase 7 — Deployment to Vercel + Railway with live demo

---

## Why This Project

RAG is the dominant pattern for grounding LLMs in enterprise data. But most implementations treat security as an afterthought. This project treats threat modeling as a first-class concern, mapping every component of the pipeline to OWASP LLM Top 10 and MITRE ATLAS before a single security control is written.

The goal is a portfolio piece that demonstrates AI engineering, security awareness, and systems thinking simultaneously — skills directly relevant to roles in tech consulting, GRC, AI/data analytics, and cybersecurity.

---

## Author

**Sebastian Uribe**
MIS Student, George Mason University (Dec 2026)
CompTIA Security+ candidate
GMU AI Club | ALPFA

[LinkedIn](https://www.linkedin.com/in/s1uribe/) | [GitHub](https://github.com/s1uribe)

---

## License

MIT — see [LICENSE](LICENSE)
