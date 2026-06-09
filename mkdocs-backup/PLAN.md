# Phase 1 Plan: Structural Design & Content Mapping

## Goal

Build the **Wiki Foundation** for the LiveBetter Hub using MkDocs (Docs-as-Code), creating a hierarchical content tree and seeding it with initial content derived from project documentation.

---

## Why MkDocs?

| Criteria | MkDocs | MediaWiki | Docusaurus |
|---|---|---|---|
| Markdown-native | Yes | No (wikitext) | Yes |
| Python ecosystem (fits RAG pipeline) | Yes | No (PHP) | No (JS) |
| Static site (easy to deploy) | Yes | No (needs DB) | Yes |
| Material theme (modern UI) | Yes | N/A | N/A |
| Search built-in | Yes | Yes | Yes |
| Multilingual support | Via plugins | Yes | Yes |
| Easy to parse for Phase 2 (vectorization) | Yes (.md files) | Hard | Yes |

**Decision: MkDocs with Material theme**

---

## Content Tree (Hierarchical Structure)

```
docs/
├── index.md                          # Welcome / Home
├── about/
│   ├── project-overview.md           # LiveBetter project background
│   ├── objectives.md                 # General project objectives
│   └── eu-alignment.md              # EU strategies alignment (Renovation Wave, EPBD, etc.)
├── hub/
│   ├── architecture.md              # Core architecture (pillars, data engine, services)
│   ├── services/
│   │   ├── certification.md         # CERTIFICATION service
│   │   ├── inspection.md            # INSPECTION service
│   │   ├── performance.md           # PERFORMANCE service
│   │   ├── renovation.md            # RENOVATION service
│   │   └── activation.md            # ACTIVATION service
│   ├── data-engine.md               # Common Data Model, Data Warehouse, BSO compliance
│   └── smart-contracts.md           # Decentralized smart contracts (T4.2)
├── work-packages/
│   ├── wp4-overview.md              # WP4 overview and tasks
│   ├── t4-1-bso-integration.md      # T4.1 - EU BSO integration
│   ├── t4-2-smart-contracts.md      # T4.2 - Decentralized smart contracts
│   ├── t4-3-data-aggregation.md     # T4.3 - Data aggregation
│   └── t4-4-virtual-assistant.md    # T4.4 - Wiki & LLM assistant
├── stakeholders/
│   ├── end-user-groups.md           # 6 End-user groups
│   └── community-of-practice.md    # CoP, Building Clinics, capacity building
├── api/
│   └── getting-started.md           # API documentation placeholder
└── faq.md                            # FAQ placeholder
```

---

## Tasks Breakdown

### 1.1 — Set up MkDocs project

- [x] Initialize MkDocs project with Material theme
- [x] Configure `mkdocs.yml` with nav structure, theme, and plugins
- [x] Add `requirements.txt` for Python dependencies

### 1.2 — Create Content Tree (directory + placeholder files)

- [x] Create all directories and `.md` files as listed above
- [x] Each file gets a title heading and a brief description of what it will contain

### 1.3 — Initial Content Seeding

- [ ] Populate `about/project-overview.md` with content from `info.md` Section 1
- [ ] Populate `hub/architecture.md` with Core Architecture content
- [ ] Populate `hub/services/*.md` with service descriptions
- [ ] Populate `work-packages/wp4-overview.md` with WP4 content
- [ ] Populate `work-packages/t4-4-virtual-assistant.md` with T4.4 phases
- [ ] Populate `stakeholders/` pages with stakeholder info

### 1.4 — Verify & Serve

- [ ] Run `mkdocs serve` locally to verify the site
- [ ] Commit everything to Git

---

## Next Phases (Future)

- **Phase 2** — Parse these `.md` files, chunk them, generate embeddings, store in ChromaDB
- **Phase 3** — RAG pipeline + system prompt engineering
- **Phase 4** — LLM server (Ollama/vLLM) + FastAPI backend
- **Phase 5** — Chat widget on the Wiki frontend
