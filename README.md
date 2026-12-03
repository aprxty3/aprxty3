<a href="https://aprxty.site">
  <img src="assets/header.svg" alt="Hi, I'm Dwi Aji Prasetyo. Software Engineer building mobile apps, backend services and AI training tools." width="100%">
</a>

Software Engineer at PT. Digital Sekuriti Indonesia. I build mobile apps, backend services and the infrastructure around AI models, with Domain-Driven Design and Clean Architecture as the default.

<p>
  <a href="https://aprxty.site"><img src="https://img.shields.io/badge/Portfolio-aprxty.site-7B82FE?style=for-the-badge" alt="Portfolio: aprxty.site"></a>
  <a href="https://www.linkedin.com/in/ajiprasetyo43/"><img src="https://img.shields.io/badge/LinkedIn-ajiprasetyo43-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://aprxty3.itch.io/"><img src="https://img.shields.io/badge/itch.io-aprxty3-FA5C5C?style=for-the-badge" alt="itch.io"></a>
  <a href="https://t.me/Aprxty"><img src="https://img.shields.io/badge/Telegram-Aprxty-26A5E4?style=for-the-badge" alt="Telegram"></a>
  <a href="mailto:d.ajiprasetyo43@gmail.com"><img src="https://img.shields.io/badge/Email-d.ajiprasetyo43-555?style=for-the-badge" alt="Email"></a>
</p>

### What I'm building at work

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://dexter.torcons.ai/"><img src="https://aprxty.site/assets/dexter_dashboard.webp" alt="Dexter" width="100%"></a>
      <b><a href="https://dexter.torcons.ai/">Dexter</a></b> <sub>in development</sub><br>
      Training and fine-tuning framework for LLM, vision and multi-modal models on PyTorch and Apple MLX.
    </td>
    <td width="33%" valign="top">
      <img src="https://aprxty.site/assets/valgonic_dashboard.webp" alt="Valgonic" width="100%">
      <b>Valgonic</b> <sub>closed source</sub><br>
      Crypto trading platform running one frozen smart-beta rotation strategy, paper and testnet only.
    </td>
    <td width="33%" valign="top">
      <a href="https://torcons.ai/id/"><img src="https://aprxty.site/assets/torcons_web.webp" alt="Torcons" width="100%"></a>
      <b><a href="https://chat.torcons.ai/">Torcons</a></b><br>
      Private AI assistant: LLM chat, web search, image and video generation, and notes in one place.
    </td>
  </tr>
</table>

### How I work with AI agents

<img src="assets/quad-layer.svg" alt="Quad-Layer Architecture: Claude Code, OpenCode and Antigravity share one memory in four layers. L0 Laya / Jev decision gate, L1 Graphify code graph, L2 OKF knowledge vault, L3 GBrain memory." width="100%">

<details>
<summary><b>What each layer does</b></summary>
<br>

Three coding agents work on the same projects as equal partners, so every fact has exactly one home and every agent reads it the same way. The layers are built on open-source tools; the architecture, rules and wiring between them are mine.

- **L0, decision gate.** A local System One model (Laya, Jev-compatible) answers "which layer knows this?" without calling an LLM, and checks destructive commands such as `rm -rf`, `git push --force` or dropping a database before they run. A heuristic fallback keeps it working when the model is down.
- **L1, [Graphify](https://github.com/Graphify-Labs/graphify).** A knowledge graph of every repository built from the AST, so agents ask for a symbol, its callers or a path between modules instead of grepping blindly.
- **L2, OKF vault.** Architecture notes, ADRs, runbooks and onboarding SOPs as Open Knowledge Format Markdown in an Obsidian vault, versioned in git.
- **L3, [GBrain](https://github.com/garrytan/gbrain).** Decisions and hand-offs between sessions, stored in PostgreSQL with pgvector, so the next agent picks up where the last one stopped.

</details>

<details>
<summary><b>Tech stack</b></summary>
<br>

- **Mobile:** Dart (Flutter), Kotlin (Jetpack Compose)
- **Backend:** Go (Echo), Python (FastAPI), Rust (Axum, Leptos)
- **Web:** TypeScript, Next.js, React, Vue, Tailwind CSS
- **Data:** PostgreSQL, Redis, RabbitMQ, NATS, S3 / Cloudflare R2
- **AI:** PyTorch, Apple MLX, Hugging Face, Ollama, Gemini
- **Tooling:** Docker, GitHub Actions, Vercel, Linux

</details>

My open-source work is pinned below. Every project, including earlier mobile apps, is on [aprxty.site](https://aprxty.site).
