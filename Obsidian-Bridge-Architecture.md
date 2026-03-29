# The Obsidian Bridge Architecture

**Date Established:** March 28, 2026

This document provides a deep-dive architectural map of how the Obsidian system is integrated into the A.I.M. framework.

## The Core Philosophy: The Decoupled Brain
A.I.M. doesn't treat Obsidian just as a note-taking app; it treats it as a **Zero-API Transport Layer** and a **Visual Subconscious**. Because building custom, secure networking layers to sync AI memory between machines is complex and expensive, A.I.M. piggybacks on Obsidian Sync (or Syncthing) to instantly distribute your agent's memory across devices while giving you a beautiful graphical map of its thoughts.

Here is exactly how the system is wired together under the hood:

---

### 1. Configuration & The Cockpit
The system relies on knowing the absolute path to your local Obsidian Vault.
*   **`scripts/aim_init.py`:** During the initial installation of A.I.M., the setup wizard explicitly asks for your "Obsidian Vault Path".
*   **`scripts/aim_config.py`:** If you want to change it later, you open the TUI Cockpit (`aim config`) and select Option 7 ("Update Obsidian Vault Path").
*   **`core/CONFIG.json`:** The absolute path is permanently stored here under `["settings"]["obsidian_vault_path"]`.

### 2. The Engine: `scripts/obsidian_sync.py`
This is the workhorse of the integration. It is a surgical mirroring script that does not blindly copy the entire A.I.M. folder (which would pollute your Obsidian graph with virtual environments and Python cache). Instead, it selectively exports only the cognitive data:
1.  **`memory/*.md`:** The hourly, daily, and weekly narrative logs.
2.  **`core/*.md`:** The `MEMORY.md` invariant rules and global prompts.
3.  **`continuity/*.md`:** The `CURRENT_PULSE.md` handoffs and `LAST_SESSION_CLEAN.md` rolling deltas.
4.  **`docs/*.md`:** Your manual project documentation.
5.  **`archive/raw/*.json` & `*.md`:** The raw flight recorders and forensic backups.

*Mechanism:* It checks the modification timestamps (`getmtime`) and only syncs files that are newer than the ones already in the Vault, ensuring the sync takes milliseconds.

### 3. Execution Triggers (The GitOps Hook)
You do not have to manually run the sync script. It is deeply embedded into the A.I.M. CLI router.
*   **`scripts/aim_cli.py`:** Whenever you execute `aim commit` to seal a Delta Ledger proposal, the CLI automatically searches for `obsidian_sync.py`. If it finds it, it spins it up silently in the background. Your Obsidian vault is updated in real-time right as your Git repository is updated.

### 4. Obsidian-Native Formatting
A.I.M. is specifically programmed to generate text that plays nicely with Obsidian's unique features.
*   **`src/handoff_pulse_generator.py`:** The system prompt for the Continuity Engine explicitly commands the AI to "use Obsidian wikilinks `[[file_path]]`". This ensures that when a new handoff is generated, it automatically creates clickable, bi-directional graph connections inside your Vault.
*   **`scripts/extract_signal.py`:** The flight-recorder extraction script is built to convert messy JSON into "beautifully formatted Obsidian-native Markdown strings."

---

### What Works Beautifully
1.  **Zero-Friction Sync:** The `obsidian_sync.py` script is highly optimized and works flawlessly alongside GitOps.
2.  **The FTS5/Vector Bypass:** Because Obsidian is just flat markdown files, you can use Obsidian's native global search to instantly find anything your AI has ever thought or done, completely bypassing the need to spin up the SQLite vector database for simple queries.
3.  **Graph View Navigation:** You can literally watch your project's architecture grow organically in Obsidian's graph view as A.I.M. automatically interlinks `[[MEMORY.md]]` with `[[CURRENT_PULSE.md]]`.

### Potential Weak Points (Areas for Future Hardening)
1.  **One-Way Sync:** Currently, `obsidian_sync.py` pushes data *from* A.I.M. *into* Obsidian. If you open Obsidian and manually edit `MEMORY.md` there, the changes won't immediately sync back into the active `aim/core/MEMORY.md` unless we build a reverse-sync listener.
2.  **JSON Bloat in Obsidian:** The script syncs `archive/raw/*.json`. While great for backups, raw JSON files don't render nicely in Obsidian and might clutter the vault's search index. It is currently being transitioned to only sync the extracted `archive/raw/markdown/*.md` files instead.