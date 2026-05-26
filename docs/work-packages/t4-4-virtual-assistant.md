# T4.4 — Virtual Wiki-Like Assistant

## Objective

Develop a virtual Wiki-like assistant powered by a Large Language Model (LLM) to guide users through the Hub, offering real-time support and easily accessible documentation on platform functionalities, APIs, and compliance requirements.

## Implementation Phases

### Phase 1: Structural Design & Content Mapping

- Create a hierarchical **Content Tree** using MkDocs
- Seed the Wiki with initial project documentation

### Phase 2: Knowledge Extraction & Vectorization

- Parse Wiki Markdown files into semantic chunks
- Generate embeddings and store in **ChromaDB**

### Phase 3: AI Logic & System Prompt Optimization

- Build **RAG pipeline**: User Query → Vector Search → Context Retrieval
- Engineer system prompts with instructions and restrictions
- Cross-reference answers with specific Wiki URLs

### Phase 4: LLM Server & Backend Implementation

- Deploy LLM (Llama 3, Mistral, or Gemma) via **Ollama** or **vLLM**
- Build **FastAPI** backend connecting Frontend ↔ Vector DB ↔ LLM
- Multilingual support for EU partner languages

### Phase 5: Frontend Integration & Final Roll-out

- Floating chat widget on Wiki pages
- End-to-end testing and deployment
