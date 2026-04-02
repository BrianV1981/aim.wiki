# The Subconscious Node: Zero-API Setup Guide

> **CORE THESIS (Phase 33):** A.I.M. uses a **Distributed Cognitive Architecture**. To keep frontline dev agents lean, fast, and focused entirely on code generation, the heavy computational lifting of memory refinement and vector chunking is offloaded to a dedicated secondary machine (The Subconscious Node). 

Rather than building complex REST APIs or dealing with Git merge conflicts, A.I.M. uses **Obsidian Sync** (or Syncthing) as a secure, "Zero-API" transport layer to pass cognitive state between machines.

---

## 🧠 The Three Cognitive Modes
When configuring an A.I.M. instance via the TUI (`aim config`), you can set the machine to one of three roles:

1. **Monolithic (Default):** The machine does everything. It writes code and refines its own memory locally.
2. **Frontline Agent:** The primary coding laptop. It generates chat transcripts but *bypasses* the token-heavy memory pipeline. It dumps its raw logs into the Obsidian Vault and waits for the Brain to process them.
3. **Subconscious Node (The Brain):** A background server. It does not write code. It strictly monitors the Obsidian Vault, crunches the incoming logs, and distills them into permanent Vector Engrams.

---

## 🛠️ Step-by-Step Architecture Setup

### 1. Establish the Transport Layer (Obsidian Vault)
Both machines must have access to the exact same directory.
1. Create a folder (e.g., `~/Desktop/AIM_Vault`).
2. Set up **Obsidian Sync** (or Syncthing/Google Drive) to ensure this folder is perfectly mirrored between the Frontline laptop and the Subconscious server.
3. Inside the Vault, ensure the following folders exist:
   - `AIM_Inbox/` (Where raw chat logs are dropped).
   - `.engrams/` (Where the final distilled memories are stored).

### 2. Configure the Frontline Agent (Your Laptop)
1. Open the terminal in your project workspace.
2. Run `aim config`.
3. Set the **Obsidian Vault Path** to the local mirrored folder (e.g., `~/Desktop/AIM_Vault`).
4. Set the **Cognitive Architecture** to `frontline`.

*Behavior:* When you run `/reincarnate`, this agent will take the raw session transcript and drop it directly into `~/Desktop/AIM_Vault/AIM_Inbox/`. It will not burn API tokens summarizing the session.

### 3. Configure the Subconscious Node (The Server)
1. SSH into your secondary machine or spare computer.
2. Install the A.I.M. CLI (`git clone https://github.com/BrianV1981/aim.git && cd aim && aim init`).
3. Run `aim config`.
4. Set the **Obsidian Vault Path** to the server's mirrored folder.
5. Set the **Cognitive Architecture** to `subconscious`.
6. Configure the LLM Provider to a heavy-reasoning model (e.g., Gemini 1.5 Pro).

### 4. Ignite the Brain Daemon
On the Subconscious Node, you only ever need to run one command:
```bash
aim daemon start
```

*Behavior:* The daemon will silently run in the background. It watches `AIM_Vault/AIM_Inbox/`. The moment Obsidian Sync drops a new transcript from the frontline agent into that folder, the daemon wakes up. It runs the 5-Tier Memory Pipeline, extracts the narrative, updates the FTS5 index, and drops the final memory shards into `AIM_Vault/.engrams/`. 

Obsidian Sync then automatically pushes those refined engrams *back* to your Frontline laptop, where your agent natively inherits the new knowledge.

---

### The Sovereign Mirror 
Because the transport layer is an Obsidian Vault, you (the human operator) can open the Vault in the Obsidian application at any time. You will see a beautiful, interactive graph of your project's memory being generated in real-time by the Subconscious Node, and you can edit any hallucination by simply typing in the markdown files.