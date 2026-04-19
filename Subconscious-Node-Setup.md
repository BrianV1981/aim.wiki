# The Subconscious Node: Zero-API Setup Guide

> **CORE THESIS (Phase 33):** A.I.M. uses a **Distributed Cognitive Architecture**. While A.I.M. can natively run monolithically (handling all tasks on your main machine), you have the *optional feature* to offload the heavy computational lifting of wiki synthesis and vector chunking to a dedicated secondary machine: The Subconscious Node (The Brain PC). This keeps frontline dev agents lean, fast, and focused entirely on code generation.

Rather than building complex REST APIs or dealing with Git merge conflicts, A.I.M. uses **Obsidian Sync** (or Syncthing) as a secure, "Zero-API" transport layer to pass cognitive state between machines.

---

## 🧠 The Three Cognitive Modes
When configuring an A.I.M. instance via the TUI (`aim config`), you can set the machine to one of three roles:

1. **Monolithic (Default):** The machine does everything. It writes code and refines its own memory locally on your primary LLM. This is the standard operational mode.
2. **[Frontline Agent](Remote-Fleet-Architecture):** The primary coding laptop. It generates chat transcripts but *bypasses* the token-heavy Wiki pipeline. It drops its extracted "Signal Skeletons" into the synced Obsidian Vault and waits for the Brain to process them.
3. **Subconscious Node (The Brain):** A background server. It does not write code. It strictly monitors the Obsidian Vault, crunches the incoming skeletons, and synthesizes them into the Permanent LLM Wiki.

---

## 🛠️ Step-by-Step Architecture Setup

### 1. Establish the Transport Layer (Obsidian Vault)
Both machines must have access to the exact same directory. Since the Persistent LLM Wiki is natively Markdown, the `wiki/` folder itself serves as the Vault.
1. Map your Obsidian Sync (or Syncthing/Google Drive) to ensure the `wiki/` folder is perfectly mirrored between the Frontline laptop and the Subconscious server.
2. Ensure the `wiki/_ingest/` drop zone exists.

### 2. Configure the Frontline Agent (Your Laptop)
1. Open the terminal in your project workspace.
2. Run `aim config`.
3. Set the **Obsidian Vault Path** to the local mirrored folder.
4. Set the **Cognitive Architecture** to `frontline`.

*Behavior:* When you run `/reincarnate`, this agent will bypass the LLM distillation. It simply embeds the raw transcript into its local `project_core.db` and drops a basic Markdown summary directly into `wiki/_ingest/`.

### 3. Configure the Subconscious Node (The Server)
1. SSH into your secondary machine or spare computer.
2. Install the A.I.M. CLI (`git clone https://github.com/BrianV1981/aim.git && cd aim && aim init`).
3. Run `aim config`.
4. Set the **Obsidian Vault Path** to the server's mirrored folder.
5. Set the **Cognitive Architecture** to `subconscious`.
6. Configure the Subconscious Wiki Daemon LLM Provider to a heavy-reasoning model (e.g., Gemini 1.5 Pro or a local Ollama model).

### 4. Ignite the Brain Daemon
On the Subconscious Node, you initiate the background process by running:
```bash
aim daemon start
```

*Behavior:* The daemon will silently run in the background. It watches `wiki/_ingest/` for `.md` files. The moment Obsidian Sync drops a new Markdown skeleton from the frontline agent into that folder, the daemon wakes up, reads the file, and elegantly weaves the new knowledge into the existing Markdown wiki files (e.g., `wiki/index.md`).

Obsidian Sync then automatically pushes those synthesized Wiki pages *back* to your Frontline laptop, where your agent natively inherits the new knowledge.

---

### The Sovereign Mirror 
Because the transport layer is an Obsidian Vault, you (the human operator) can open the Vault in the Obsidian application at any time. You will see a beautiful, interactive graph of your project's memory being generated in real-time by the Subconscious Node, and you can edit any hallucination by simply typing in the markdown files.