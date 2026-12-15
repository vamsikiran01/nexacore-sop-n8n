# NexaCore SOP RAG Assistant (No-Code AI Agent)

An automated **Retrieval-Augmented Generation (RAG)** chatbot built with **n8n**, **Google Gemini**, and **Supabase (`pgvector`)** that converts static company Standard Operating Procedure (SOP) documents into an interactive, context-aware Q&A assistant.

## Architecture Overview

The workflow is divided into two modular pipelines:

1. **Document Ingestion Pipeline:**
   * Fetches company SOP documents from **Google Drive**.
   * Splits policy text into semantic chunks using the n8n Data Loader.
   * Generates dense vector embeddings using **Google Gemini Embeddings (`models/text-embedding-004`)**.
   * Stores vectors and document metadata inside a **Supabase PostgreSQL (`pgvector`)** table.

2. **Conversational Retrieval Pipeline:**
   * Captures user queries through the n8n **Chat Trigger** interface.
   * Retrieves the top-matching SOP chunks from **Supabase Vector Store** using similarity search (`topK: 2`).
   * Maintains multi-turn conversation context via **Window Buffer Memory**.
   * Synthesizes grounded, policy-accurate answers using the **Google Gemini Chat Model** with tuned temperature (`0.2`), retrieval limits, and output token constraints.

## Tech Stack

* **Workflow Orchestration:** n8n
* **LLM & Embeddings:** Google Gemini API, Google Gemini Embeddings (`text-embedding-004`)
* **Vector Database:** Supabase (`pgvector`)
* **Document Source:** Google Drive

## Repository Structure

```text
├── workflows/
│   └── nexacore-sop-rag-workflow.json   # Exported n8n RAG workflow
├── screenshots/
│   ├── workflow-architecture.png        # End-to-end n8n node canvas
│   └── chat-demo.png                    # Live SOP Q&A interaction
├── Dockerfile                           # Self-hosted n8n container setup
├── render.yaml                          # Render deployment blueprint
└── README.md
```

## Live Demo & Workflow Execution

https://github.com/user-attachments/assets/6a872564-60b7-4daa-a808-5571a3d28f17

> **Demo Walkthrough:** 40-second end-to-end execution showing the n8n RAG pipeline retrieving SOP policies from Supabase (`pgvector`) and generating grounded answers with Google Gemini.

### Workflow Canvas & Output Preview

![Workflow Architecture](screenshots/workflow-architecture.png)

![Chat Demo](screenshots/chat-demo.png)

> **Sample Query:** *"Tell me about the work from home policy."*  
> **Agent Behavior:** Queries the Supabase vector store for matching WFH policy sections, injects the retrieved context into the Gemini prompt, and returns a concise, policy-grounded response while retaining session history for follow-up questions.
