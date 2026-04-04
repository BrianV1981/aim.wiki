# The Subconscious Node: Zero-API Setup Guide

> **CORE THESIS (Phase 33):** A.I.M. uses a **Distributed Cognitive Architecture**. While A.I.M. can natively run monolithically (handling all tasks on your main machine), you have the *optional feature* to offload the heavy computational lifting of memory refinement and vector chunking to a dedicated secondary machine: The Subconscious Node (The Brain PC). This keeps frontline dev agents lean, fast, and focused entirely on code generation.

Rather than building complex REST APIs or dealing with Git merge conflicts, A.I.M. uses **Obsidian Sync** (or Syncthing) as a secure, "Zero-API" transport layer to pass cognitive state between machines.

---

## 🧠 The Three Cognitive Modes
When configuring an A.I.M. instance via the TUI (`aim config`), you can set the machine to one of three roles:

1. **Monolithic (Default):** The machine does everything. It writes code and refines its own memory locally on your primary LLM. This is the standard operational mode.
2. **[Frontline Agent](Remote-Fleet-Architecture):** The primary coding laptop. It generates chat transcripts but *bypasses* the token-heavy memory pipeline. It dumps its raw logs into the Obsidian Vault and waits for the Brain to process them.
3. **Subconscious Node (The Brain):** A background server. It does not write code. It strictly monitors the Obsidian Vault, crunches the incoming logs, and distills them into permanent Vector [Engrams](Layered-Engram-Architecture).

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

*Behavior:* When you run `/reincarnate` or `aim update`, this agent will take the raw session transcript and drop it directly into `~/Desktop/AIM_Vault/AIM_Inbox/`. When the refined memory sheet is eventually processed and appended to your `MEMORY.md`, **all of the prior, underlying raw memories and logs will be deleted**. This ensures your workspace remains clean and token-efficient, keeping only the final distilled truth.

### 3. Configure the Subconscious Node (The Server)
1. SSH into your secondary machine or spare computer.
2. Install the A.I.M. CLI (`git clone https://github.com/BrianV1981/aim.git && cd aim && aim init`).
3. Run `aim config`.
4. Set the **Obsidian Vault Path** to the server's mirrored folder.
5. Set the **Cognitive Architecture** to `subconscious`.
6. Configure the LLM Provider to a heavy-reasoning model (e.g., Gemini 1.5 Pro).

### 4. Ignite the Brain Daemon
On the Subconscious Node, you initiate the background process by running:
```bash
aim daemon start
```

*Behavior:* The daemon will silently run in the background. It watches `AIM_Vault/AIM_Inbox/`. The moment Obsidian Sync drops a new transcript from the frontline agent into that folder, the daemon wakes up. It runs the 5-Tier Memory Pipeline, extracts the narrative, updates the FTS5 index, and drops the final memory shards into `AIM_Vault/.engrams/`. 

**Daemon Timing:** The frequency at which the daemon runs or polls is **completely adjustable via the TUI** (`aim config`). It is not hardcoded to a static interval (like 30 days, which would be disastrous for a fast-moving project). You can configure the timer to match your exact workflow needs.

Obsidian Sync then automatically pushes those refined engrams *back* to your Frontline laptop, where your agent natively inherits the new knowledge.

---

### The Sovereign Mirror 
Because the transport layer is an Obsidian Vault, you (the human operator) can open the Vault in the Obsidian application at any time. You will see a beautiful, interactive graph of your project's memory being generated in real-time by the Subconscious Node, and you can edit any hallucination by simply typing in the markdown files.