# Architecture Overview

A.I.M. uses a **Decoupled Exoskeleton** architecture. It does not use a standard RAG pipeline. Its core insight is separating **what requires an LLM** from **what doesn't** — and ruthlessly offloading everything that doesn't.

### 1. The Dual-Search Brain
A.I.M. maintains two types of memory:
- **The Persistent LLM Wiki:** A human-readable, structural Markdown knowledge base (`memory-wiki/`).
- **The Engram DB:** A high-fidelity, local SQLite vector database (`archive/project_core.db`) utilizing Hybrid RAG (semantic + lexical search).

### 2. The Subconscious Daemon
Instead of forcing the active coding agent to index its own memory, A.I.M. uses a background "Subconscious Daemon". When a session ends, a deterministic Python script extracts the "Signal Skeleton" (core takeaways) from the raw JSON transcript, reducing token weight by up to 85%. The background daemon then weaves this signal into the markdown Wiki.

### 3. The Reincarnation Protocol
To overcome context window limits (the "Amnesia Problem"), A.I.M. automates the handoff between agent vessels. When an agent's context is full, the Reincarnation Protocol extracts the active context, generates a "Gameplan", and spawns a fresh `tmux` session. The new agent wakes up with a clean context window but perfect epistemic certainty of its goals.

### 4. The GitOps Bridge
A.I.M. enforces a strict, atomic workflow using Git Worktrees (`aim fix <id>`), semantic releases (`aim push`), and mandatory bug reporting (`aim bug`). This prevents "agent drift" and ensures that every change is tied to a specific issue and deployed atomically.

### 5. Sandboxed Skills & The DataJack Protocol
Capabilities are extended via a modular skill system executed within a secure bubblewrap sandbox. The DataJack protocol allows you to package massive documentation sets into portable `.engram` cartridges and share them globally via a decentralized BitTorrent swarm.