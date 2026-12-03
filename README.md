# n8n-multi-agent-customer-support

# TechFlow AI — Multi-Agent Customer Support & CRM Automation

[![n8n](https://img.shields.io/badge/Orchestration-n8n-EA4B71?style=flat-square&logo=n8n)](https://n8n.io/)
[![LLM](https://img.shields.io/badge/LLM-Groq%20(Qwen%203.8%2027B)-F55036?style=flat-square)](https://groq.com/)
[![Vector DB](https://img.shields.io/badge/Vector%20Store-Supabase-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com/)
[![Database](https://img.shields.io/badge/Memory-PostgreSQL-336791?style=flat-square&logo=postgresql)](https://www.postgresql.org/)

An end-to-end **Multi-Agent AI Customer Support System** built with **n8n** for **TechFlow GmbH**. The system combines **Retrieval-Augmented Generation (RAG)** with **autonomous CRM operations** to handle German-language customer inquiries, perform real-time account updates, and trigger automated email confirmations.

---

## System Architecture

The solution is decoupled into two modular n8n pipelines:

### 1. RAG Data Ingestion Pipeline (`workflows/01-rag-data-ingestion.json`)
![Workflow A - Data Ingestion](assets/workflow-a-ingestion.png)
- **Document Loading:** Ingests internal PDF documentation (pricing plans, SLA agreements, and contract policies).
- **Chunking & Embeddings:** Applies recursive text splitting and generates dense vector embeddings.
- **Vector Indexing:** Stores and indexes vectors in **Supabase (`pgvector`)** for low-latency semantic retrieval.

### 2. Multi-Agent Support & CRM Orchestrator (`workflows/02-multi-agent-customer-support.json`)
![Workflow B - Multi-Agent Support](assets/workflow-b-agents.png)
- **Intent Router Agent:** Stateless classifier (`Temperature = 0`) paired with a **Structured Output Parser** that deterministically classifies user intent into `rag` (informational) or `action` (CRM modification).
- **RAG Agent:** Queries **Supabase Vector Store** to deliver accurate answers regarding plans, pricing, and terms.
- **Action Agent:** Executes live CRM tasks using dynamic `$fromAI()` tool parameters:
  - `Get_Kunde`: Retrieves customer records by `Kundennummer` from Google Sheets.
  - `Update_Kunde`: Updates subscription plans (`Plan`) and account status (`Status`) in Google Sheets.
  - `Send_Confirmation_Email`: Dispatches personalized German confirmation emails via Gmail immediately after a successful database update.
- **Shared Conversation Memory:** Uses **PostgreSQL Chat Memory** keyed by `sessionId` so context persists across agent handoffs.

---

## Repository Structure

```text
n8n-multi-agent-customer-support/
├── workflows/
│   ├── 01-rag-data-ingestion.json             # Workflow A: PDF ingestion & Supabase vector indexing
│   └── 02-multi-agent-customer-support.json   # Workflow B: Router, RAG Agent, Action Agent & Tools
├── data/
│   ├── docs/                                  # Internal PDF documents for the knowledge base
│   └── kunden-template.csv                    # Google Sheets CRM schema & sample customer data
├── assets/
│   ├── workflow-a-ingestion.png               # Architecture screenshot of Workflow A
│   └── workflow-b-agents.png                  # Architecture screenshot of Workflow B
├── .gitignore
└── README.md
