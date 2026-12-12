### Sup, I'm Art 👋 

I build Python automation, AI-assisted tools, and production-ready data pipelines. I like systems that are fast, reliable, and easy to debug.

[![Telegram](https://img.shields.io/badge/Telegram-@sleept1ght-2CA5E0?style=flat&logo=telegram&logoColor=white)](https://t.me/sleept1ght)
[![Email](https://img.shields.io/badge/Email-sleepti3ht@gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:sleepti3ht@gmail.com)

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![Asyncio](https://img.shields.io/badge/Asyncio-20232A?style=flat&logo=python&logoColor=white)](https://docs.python.org/3/library/asyncio.html)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Playwright](https://img.shields.io/badge/Playwright-45ba4b?style=flat&logo=playwright&logoColor=white)](https://playwright.dev/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io)
[![MCP](https://img.shields.io/badge/MCP-FastMCP-8B5CF6?style=flat&logoColor=white)](https://modelcontextprotocol.io)
[![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=flat&logo=tauri&logoColor=black)](https://tauri.app)
[![LangGraph](https://img.shields.io/badge/LangGraph-1.0%2B-b58900?style=flat)](https://langchain-ai.github.io/langgraph/)
[![dev.to](https://img.shields.io/badge/dev.to-articles-000000?style=flat&logo=dev.to&logoColor=white)](https://dev.to/sleepti3ht)

  <p align="center">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=8B5CF6&center=true&vCenter=true&width=435&lines=Building+async+systems;Designing+AI+agents;Crafting+data+pipelines" alt="Typing SVG" />
  </p>

**Selected projects**

- [**Panopticon CVE Map**](https://github.com/sleepti3ht/Panopticon) `open-source` — Desktop app for vulnerability analysis with CISA KEV + local AI agent (MCP + OpenRouter). ~15 MB binary, ~80 MB idle RAM vs ~150 MB / ~300 MB Electron equivalents. [dev.to](https://dev.to/sleepti3ht/building-panopticon-a-local-first-cve-intelligence-map-with-tauri-2-rust-python-4p6p). Code selected by XERJ Corpus Hub as a reference implementation for AI coding agents.
- [**RemVest**](https://github.com/sleepti3ht/RemVest) `open-source` — Local-first memory layer for LLMs: highlight a fact in one chat, and Rem injects it into every subsequent prompt across sessions. Hybrid retrieval (FTS5 trigram + sqlite-vec KNN, RRF k=60) with recall@5 1.000 vs 0.850 pure-FTS. Resident NDJSON JSON-RPC daemon cuts GUI IPC from 300-800 ms to 2.2-2.7 ms. CLI + MCP server + Tauri 2 desktop chat over one SQLite WAL DB. Published on [`PyPI` v0.3.2](https://pypi.org/project/remvest/) via OIDC, Windows NSIS installer in Releases (~35 MB, no Python required). [dev.to](https://dev.to/sleepti3ht/remvest-human-curated-memory-for-llms-one-sqlite-brain-three-clients-574l)
- [**Murmur**](https://github.com/sleepti3ht/Murmur) `open-source` — Zero-Knowledge secret scanner for Git hooks (pre-commit + pre-push). SHA-256 hashes and masks only, raw secrets never touch disk, terminal or network. Hook overhead 29-80 ms on clean commits, Tauri 2 dashboard with 5-tab observability. v1.10.0.
- [**CiLydian**](https://github.com/sleepti3ht/CiLydian) `open-source` — Self-hosted agentic CI pipeline on LangGraph: spec → coder → advisory LLM judge → deterministic gates (ruff + pytest). Bounded repair loop with early abort when the coder gets stuck, self-learning instincts (F821 lessons injected into coder prompts), SQLite verdict cache exported to promptfoo eval corpus. Published to PyPI via OIDC trusted publishing. Companion [cilydian-studio](https://github.com/sleepti3ht/cilydian-studio): Textual TUI with human-in-the-loop interrupts and checkpoint resume after Ctrl+C.
- [**Market Analytics Bot**](https://github.com/sleepti3ht/Market-Analytics-Bot) `open-source` — Real-time arbitrage analytics with MCP server and Streamlit dashboard. Published as a free AI Skill on [Agensi](https://www.agensi.io/skills/cs2-skins-arbitrage-mcp) (marketplace for Claude/Cursor agents).
- [**Aero**](https://github.com/sleepti3ht/AeroUi) `open-source` — Windows File Explorer opacity control with atomic config writes.
- [**Sanity**](https://github.com/sleepti3ht/SanityBot) `private` — High-frequency trading bot with WebSocket + REST fallback, 0 HTTP 429 on 56M+ items. Architecture documented in README.
- [**GooEye**](https://github.com/sleepti3ht/GooEye) `private` — Goofish sniper bot with multi-user isolation, mtop API interception, 0 CAPTCHA on 44k+ items.

**What I enjoy building**

- **Async systems** that survive edge cases (WebSocket + REST fallback, retry with backoff)
- **AI agents** with structured tools (MCP servers, function calling, evals)
- **Data pipelines** that don't lose data (atomic writes, deduplication, cleanup)
- **Desktop apps** with local-first storage (SQLite, no cloud dependency)
- **Security tools** that respect privacy (Zero-Knowledge, no telemetry)
- **Systems with contracts** — clear inputs, predictable outputs, no magic

**Currently maintaining / learning**

- 🧠 **RemVest** — local-first AI memory (human in the loop)
- 🚀 **Panopticon CVE Map** — CISA KEV integration, MD export, versioned chat
- 🔒 **Murmur** — Zero-Knowledge secret scanner (pre-commit security layer)
- 🤖 **CiLydian** — agentic CI on LangGraph
- 📚 **Exploring:** RAG architecture, eval frameworks (Langfuse/Ragas), ClickHouse
