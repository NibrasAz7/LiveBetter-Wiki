# LiveBetter T4.4 — Wiki & LLM Virtual Assistant

Wiki and LLM-powered virtual assistant for the LiveBetter Common European Digital Buildings Hub.

## Quick Start

```bash
# Create virtual environment
python -m venv .venv
.venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Serve the Wiki locally
mkdocs serve
```

Then open `http://127.0.0.1:8000` in your browser.

## Project Structure

- `docs/` — Wiki content (Markdown files)
- `mkdocs.yml` — MkDocs configuration
- `info.md` — Original project notes and background
- `PLAN.md` — Phase 1 implementation plan

## Phases

1. **Structural Design & Content Mapping** ← current
2. Knowledge Extraction & Vectorization
3. AI Logic & System Prompt Optimization
4. LLM Server & Backend Implementation
5. Frontend Integration & Final Roll-out
