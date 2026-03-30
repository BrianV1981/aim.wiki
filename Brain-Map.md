## 1. The Failsafe Snapshot Layer
*   **Trigger:** Executed silently in the background on every turn by `hooks/failsafe_context_snapshot.py`.
*   **Function:** Saves a rolling JSON backup of the active transcript to `continuity/INTERIM_BACKUP.json` and a rolling markdown text tail to `continuity/FALLBACK_TAIL.md`.
*   **Purpose:** If the process is forcefully killed or crashes due to an out-of-memory error, the `aim crash` command utilizes this snapshot to rescue the session signal without losing progress.

## 2. The Continuity Pulse (Short-Term Handoff)
*   **Trigger:** Executed by `aim reincarnate` via `src/handoff_pulse_generator.py`.
*   **Function:** Extracts the "Signal Skeleton" (via `scripts/extract_signal.py`) to drop the token weight by 85%. Then generates the `CURRENT_PULSE.md` (the State) and writes the explicit directive to `continuity/REINCARNATION_GAMEPLAN.md`.
*   **Purpose:** To teleport context to a fresh agent before "System Prompt Fade" occurs.

## 3. The Central Engram DB (The Subconscious)
*   **Trigger:** Automatically re-indexes upon changes via `src/bootstrap_brain.py` and `aim ingest`.
*   **Storage:** `archive/engram.db` (Local SQLite database).
*   **Function:** Uses Hybrid RAG. Chunks data, converts to semantic vectors (Nomic), and maintains an FTS5 lexical index for exact string matching.

## 4. Sovereign Synchronization (The Export Layer)
*   **Trigger:** `src/sovereign_sync.py` running in the background.
*   **Function:** SQLite databases do not merge well in Git. This script translates the `engram.db` into pure, deterministic `.jsonl` files in `archive/sync/`.
*   **Purpose:** Provides a human-readable, eternally durable, Git-friendly backup of the entire brain. If the DB corrupts, `src/back-populator.py` rebuilds it entirely from these flat files.