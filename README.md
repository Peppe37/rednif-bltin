# rednif-bltin: AI-Powered Semantic File Explorer

**rednif-bltin** is a desktop file manager designed to transcend the rigid paradigm of traditional file paths and folders. By leveraging Artificial Intelligence, it indexes, categorizes, and retrieves documents based on their **semantic meaning** and content, ensuring you find what you need by context, not just description.

---

## Vision: Content Over Paths

In a world overflowing with digital documents, hierarchies often become obstacles. `rednif-bltin` aims to build a **local knowledge engine** that understands your files. Whether it's a research paper, an invoice, or a source code snippet, the app treats your data as a searchable, interconnected graph.

---

## Key Features

### Intelligent Indexing & Real-Time Watching

- **Multi-format Extraction:** Seamless text extraction from PDF, DOCX, TXT, MD, CSV, and more.
- **Semantic Embeddings:** Converts document contents into high-dimensional vectors for semantic retrieval.
- **`notify` Core:** Uses Rust's `notify` crate for instant index updates upon file creation, modification, or deletion.

### Hybrid Semantic Retrieval

- **Natural Language Search:** Find files using human-like queries: _"Show me the project specifications I discussed with the engineering team last quarter"_.
- **Hybrid Search Engine:** Combines `tantivy` (keyword-based) with vector search (meaning-based) for ultimate accuracy.

### Smart Management & AI Interaction

- **Auto-Tagging:** AI-driven metadata generation for new or modified documents.
- **Knowledge Graph:** Uses **SurrealDB** (embedded) to model relationships between entities (e.g., _"File A mentions Company B"_).
- **Intelligent Mass Rename:** Content-aware file renaming to turn `scan_001.pdf` into `Electricity_Bill_Jan2026.pdf`.
- **RAG & Chat:** Chat directly with your files to summarize, extract data, or ask questions using indexed context.

### Privacy & Performance First

- **Tauri + Rust:** Native performance with a minimal memory footprint and high security.
- **Local AI (Ollama/Candle):** Support for local LLMs ensures sensitive data never leaves your machine.
- **BYOK (Bring Your Own Key):** Securely integrate cloud-based models (OpenAI, Anthropic, Gemini) using the system keychain.

---

## Tech Stack

- **Frontend:** [Tauri](https://tauri.app/), [React](https://react.dev/), [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/)
- **Backend Core:** [Rust](https://www.rust-lang.org/)
- **Search Engine:** [Tantivy](https://docs.rs/tantivy) (Full-text)
- **Databases:**
  - **SQLite (`rusqlite`):** For deterministic metadata (paths, hashes, dates).
  - **SurrealDB (Embedded):** For modeling the local Knowledge Graph.
- **AI/ML:** `async-openai`, `ort` (ONNX Runtime) for local embeddings, and `candle` for offline inference.

---

## Project Structure

```text
.
├── frontend/             # Desktop application (React + Tauri)
│   ├── src/              # UI components, state, and browser logic
│   └── src-tauri/        # Tauri Rust bridge (commands & system events)
├── backend/              # Core logic crates (independent, reusable Rust modules)
│   ├── services/         # Indexing, search, and AI orchestration
│   └── core/             # Base primitives and models
└── docs/                 # Documentation (PRD, design notes, schemas)
```

---

## Getting Started

_(Work in Progress)_

1. **Prerequisites:**
   - [Rust](https://www.rust-lang.org/learn/get-started) (latest stable)
   - [Bun](https://bun.sh/) (or Node.js/NPM)
   - [Tauri CLI](https://tauri.app/v1/guides/getting-started/prerequisites)

2. **Clone & Install:**

   ```bash
   git clone https://github.com/Peppe37/rednif-bltin.git
   cd rednif-bltin/frontend
   bun install
   ```

3. **Development Mode:**
   ```bash
   bun run tauri dev
   ```
