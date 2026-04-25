# A.I.M. (Actual Intelligent Memory)

**"Treat your AI like a bot, not an oracle. Built by a gamer, for the trenches."**

A.I.M. is an open-source engineering OS designed to cure the "Amnesia Problem" of autonomous AI agents. It wraps around your CLI agent (Gemini CLI / Claude Code) and forces it to act like a disciplined Principal Engineer. 

## 🛑 The Problem: The 50-Turn Spaghetti Code

If you let an AI agent code autonomously, it is brilliant for the first 10 turns. By turn 50, its context window is overflowing, it forgets your architectural rules, it hallucinates answers, and your repository degrades into unmaintainable spaghetti code.

The industry's current answer is to build a bigger context window. That's like giving a highly distractible worker a bigger desk and hoping they get more organized.

A.I.M.'s answer is a strict Standard Operating Procedure, a memory sieve, and a leash.

## 🚀 The Solution: A Sovereign Exoskeleton

A.I.M. externalizes the agent's memory into a local SQLite database, automates its Git lifecycle, and prunes its thoughts in the background. It provides four killer features:

1. **The Decoupled Brain:** A.I.M. separates what requires an LLM from what doesn't. A deterministic Python script ("The Harvester") mechanically strips the noise out of your session logs, reducing token weight by up to 85% before an LLM ever touches your memory database.
2. **The GitOps Bridge:** AI agents are strictly forbidden from writing code on `main`. A.I.M. forces agents to use `aim bug` to write an issue, `aim fix` to isolate their work in a Git Worktree, and `aim push` to deploy atomically. Every regression is instantly revertible.
3. **The Reincarnation Protocol:** When an agent's context window inevitably fills up, A.I.M. mechanically extracts its active context, writes a "Gameplan", and spawns a fresh `tmux` session. The new agent wakes up with a clean context window but perfect epistemic certainty of its goals.
4. **The Sovereign Swarm & DataJack:** Package 10,000 pages of documentation into a single `.engram` cartridge and share it peer-to-peer via BitTorrent. Your agent wakes up with pre-calculated semantic recall of an entire framework. Zero embedding calls required.

## ⚠️ The "Vibe Coding" Origin

A.I.M. wasn't built by a machine learning researcher in Silicon Valley. It was built by a gamer who spent years writing automation bots for MMOs like Asheron's Call and Star Wars Galaxies. 

When you automate an MMO character, you learn quickly that you can't rely on "magic." You need rigid guardrails, clearly defined scopes, inventory management, and watchdog timers to reset the bot when it inevitably wanders off path. A.I.M. applies this exact philosophy to LLMs. Instead of trying to build a smarter brain, A.I.M. provides the operating system.

---

## Quick Links
- [Installation Guide](Installation-Guide)
- [Quickstart Tutorial](Quickstart-Tutorial)
- [User Guide (Daily Operations)](User-Guide)
- [Configuration and Variables](Configuration-and-Variables)
- [Architecture Overview](Architecture-Overview)
- [Roadmap](Roadmap)

## Deep Dives & Philosophy
Looking for our raw benchmark logs, deep architectural maps, or the design history of A.I.M.? 
👉 **[Explore the A.I.M. Knowledge Base (Public Obsidian Vault)](https://github.com/BrianV1981/aim-wiki)**

---
☕ **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/brianv1981)