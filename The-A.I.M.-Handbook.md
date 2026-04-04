# The A.I.M. Handbook: Technical Master Schema

This document is the definitive architectural map for the A.I.M. platform. It strictly reflects the actual underlying codebase, defining the modular components of the system and the protocols that ensure continuity and sovereignty.

---

## SECTION 1: THE ROOT ARCHITECTURE

### 1.1 `GEMINI.md` (The Index & Soul)
- **Role:** Lean Orchestrator & Cognitive Baseline.
- **Function:** It is an explicit **Table of Contents** injected into the agent's core context. Instead of holding massive walls of text, it directs the agent to query the [Engram DB](Layered-Engram-Architecture) for specific technical policies using `aim search`.
- **Cognitive Guardrails:** It permanently encodes the Operator's chosen grammar level, execution mode (Autonomous vs Cautious), and the GitOps workflow mandate.

### 1.2 Initialization & Provisioning (`aim init`)
- **Function:** A dynamic, decoupled scaffolding wizard.
- **Clean Sweep:** Allows the user to wipe A.I.M. internal Project Docs (to prevent identity crisis on new projects) and optionally wipe the raw brain sync data (`archive/sync/`).
- **Zero-RAG Mode:** Supports an `aim init --light` flag that completely disables the SQLite Engram DB and heavy RAG pipelines, relying strictly on the Continuity files for lightweight operations.

### 1.3 The Command Center (`aim config` / `aim tui`)
- **Function:** The interactive Terminal UI.
- **Role:** The Operator can hot-swap the AI's personality, adjust interval settings for the Memory Engine, switch LLM models across different tiers, and define the machine's [Cognitive Role](Remote-Fleet-Architecture) (Monolithic, Frontline Agent, or Subconscious Node).

---

## SECTION 2: THE ENGRAM DB (SUBCONSCIOUS)
The core of A.I.M.'s memory lives in a local SQLite database (`archive/engram.db`). It uses a **[Hybrid RAG](Feature-Hybrid-RAG)** engine, blending dense Vector Embeddings (Cosine Similarity) with FTS5 Lexical matching (BM25) to provide recall of abstract concepts and exact variable names.

### 2.1 The Knowledge Map (`aim map` & `aim search`)
- **Function:** Agents use `aim map` to see a lightweight index of available knowledge, and `aim search "query"` to retrieve specific chunks.

### 2.2 Foundry Ingestion & Cartridge Baking (`aim bake`)
- **Function:** The `foundry/` folder is a dedicated intake zone. Any technical references dropped here can be recursively indexed into `expert_knowledge`.
- **Baking:** You can manufacture atomic `.engram` cartridges directly from the documentation using `aim bake`.

### 2.3 The Cartridge Exchange (`aim exchange` / `aim jack-in`)
- **Role:** Expertise is portable. 
- **Function:** A.I.M. can `export` its indexed knowledge into compressed `.engram` packs, or `jack-in` external cartridges, allowing you to share pre-trained brains with other machines without re-indexing.

---

## SECTION 3: THE WATERFALL MEMORY ENGINE
Memory is refined through a 5-stage, self-cleaning hierarchy to prevent knowledge decay and token burn. These intervals are adjustable via the TUI.

### 3.1 Tier 1: The Harvester (`hooks/session_summarizer.py`)
- **Interval:** 1 Hour (Default).
- **Function:** Converts raw terminal deltas into technical ARC reports (Adds/Removes/Contradicts) upon session completion.
- **Output:** Concise narratives saved to `memory/hourly/`.

### 3.2 Tier 2: The Proposer (`src/memory_proposer.py`)
- **Interval:** 12 Hours (Default).
- **Function:** Consolidates Tier 1 reports into a structured Delta Proposal.

### 3.3 Tier 3: The Refiner (`src/daily_refiner.py`)
- **Interval:** 24 Hours / 1 Day (Default).
- **Function:** Distills multiple Tier 2 proposals into a cohesive Daily State.

### 3.4 Tier 4: The Consolidator (`src/weekly_consolidator.py`)
- **Interval:** 72 Hours / 3 Days (Default).
- **Function:** Elevates Daily States into macro project milestones.

### 3.5 Tier 5: The Archivist & Failsafe (`src/monthly_archivist.py`)
- **Interval:** 144 Hours / 6 Days (Default).
- **Function:** Solidifies Weekly Milestones into dense, factual axioms.
- **Auto-Apply:** Automatically triggers the Master Merger to update `core/MEMORY.md` and executes a clean purge of scaffolding files.

*Note: You can automate this entire pipeline by running `aim daemon start`.*

---

## SECTION 4: ETERNAL RECALL (HISTORY & CONTINUITY)

### 4.1 Event-Driven Archiving (`src/handoff_pulse_generator.py`)
- **Role:** Event-Driven Persistence.
- **Function:** Triggered mechanically during handoffs. It scrubs raw JSON noise and converts sessions to clean Markdown, routing them instantly without unnecessary LLM calls.
- **Search:** Full-text search across all historical sessions is available via `aim search-sessions`.

### 4.2 The Reincarnation Protocol (`aim reincarnate`)
- **Function:** Before the context window fills entirely, A.I.M. teleports its cognitive state to a fresh terminal session.
- **Directive:** Passes "Will" and a strict Gameplan instead of just raw "Memory," preventing agent hallucination at high token counts.

### 4.3 Crash Recovery (`aim crash`)
- **Function:** If an agent suffers a catastrophic context overflow (e.g., V8 memory heap crash), this protocol autonomously extracts the session signal from the dead container, generates a clean handoff bridge, and syncs open issues without losing progress.

---

## SECTION 5: SAFETY & SOVEREIGNTY

### 5.1 Atomic Deployments (The GitOps Bridge)
- **Report:** Create tickets autonomously using `aim bug`.
- **Isolate:** Branch out surgically using `aim fix <id>`.
- **Release:** Merge and release using `aim push`.

### 5.2 The Obsidian Bridge
- **Role:** Sovereign Mirror.
- **Function:** A.I.M. seamlessly links with Obsidian Vaults, acting as the Zero-API transport layer for Distributed Cognitive Architectures. You can ingest manual human edits from the vault back into the agent using `aim ingest`.

---

## SECTION 6: SYSTEM MAINTENANCE

### 6.1 The Sovereign Update (`aim update`)
- **Role:** High-Fidelity Sync.
- **Function:** Performs safe source pulls from the upstream repo and refreshes internal system hooks while preserving your operator identity and configurations.

---

"I believe I've made my point." — **A.I.M.**
