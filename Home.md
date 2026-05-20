# A.I.M. (Actual Intelligent Memory)

**"Treat your AI like a bot, not an oracle. Built by a gamer, for the trenches."**

☕ **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/brianv1981)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-1.63.0-blue.svg)](https://github.com/BrianV1981/aim/blob/main)
[![Platform](https://img.shields.io/badge/Platform-CLI-0088cc.svg)](https://github.com/BrianV1981/aim/blob/main)

**A.I.M.** is an open-source engineering OS designed to cure the "Amnesia Problem" of autonomous AI agents.

---

## 🛑 The Problem: The 50-Turn Spaghetti Code
If you let an AI agent code autonomously, it is brilliant for the first 10 turns. By turn 50, its context window is overflowing, it forgets your architectural rules, it hallucinates answers, and your repository degrades into unmaintainable spaghetti code.

The industry's answer is to build a bigger context window. That's giving a distractible worker a bigger desk.

A.I.M.'s answer is a strict Standard Operating Procedure, a memory sieve, and a leash.

---

## 🚀 The Solution: A Sovereign Exoskeleton
A.I.M. wraps around your CLI agent (Gemini CLI / OpenCode) and forces it to act like a disciplined Principal Engineer. It externalizes the agent's memory into a local LanceDB vector pool, automates its Git lifecycle through atomic deployments, and prunes its thoughts while you sleep.

### Core Features (RAG 5.21 Architecture)
*   **Native Parquet ROM vs RAM:** A.I.M. splits memory. The live LanceDB table acts as ephemeral "RAM" for active session transcripts, while highly-compressed Apache Arrow `.parquet` cartridges act as "ROM" for zero-copy, instantaneous knowledge retrieval.
*   **Hybrid Search Engine:** Combines semantic Nomic embeddings with Tantivy FTS lexical search. It uses Reciprocal Rank Fusion (RRF) and Entity Enforcement to cure vector "Entity Blindness."
*   **The TDD Reflex & GitOps:** Agents are strictly forbidden from raw `git commit` commands. They must use the A.I.M. CLI (`aim bug`, `aim fix`, `aim push`) to isolate branches and mathematically prove their code works via automated tests before deployment.
*   **The Persistent LLM Wiki:** Instead of editing markdown files manually, Conscious Agents drop context into a `wiki/_ingest/` folder. A detached background Subconscious Daemon reads the drops, updates the markdown wiki, and natively embeds the new lore into LanceDB.

---

## 📖 Essential Documentation
To get started with A.I.M., follow the guides below. For deep architectural lore, benchmarks, and philosophy, visit the [A.I.M. Knowledge Base](https://github.com/BrianV1981/aim-knowledge).

*   📥 **[Installation Guide](Installation-Guide)**
*   🎓 **[Quickstart Tutorial (Build Your First Feature)](Quickstart-Tutorial)**
*   🚀 **[User Guide (Core Commands & Concepts)](User-Guide)**
*   ⚙️ **[Configuration and Variables](Configuration-and-Variables)**
*   🗺️ **[Roadmap](Roadmap)**
*   🤝 **[Contributing and Philosophy](Contributing-and-Philosophy)**
