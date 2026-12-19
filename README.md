<p align="center">
  <img src="./hero.svg" width="100%" alt="Ashwin Sathish — Local-first systems builder" />
</p>

<p align="center">
  <a href="https://github.com/ashwinsathish24/idesigner">idesigner</a> ·
  <a href="https://www.linkedin.com/in/shw1n24/">LinkedIn</a> ·
  <a href="mailto:shw1nn24@gmail.com">shw1nn24@gmail.com</a>
</p>

<p align="center">
  <img src="./about.svg" width="100%" alt="About Ashwin Sathish" />
</p>

---

### Pinned · [idesigner](https://github.com/ashwinsathish24/idesigner)

Drag-and-drop visual UI designer for **Slint** — inspired by `pyside6-designer` and Figma.

<p align="center">
  <a href="https://github.com/ashwinsathish24/idesigner">
    <img src="https://raw.githubusercontent.com/ashwinsathish24/idesigner/main/assets/preview.png" width="100%" alt="idesigner preview" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-0d1117?style=flat-square&logo=rust&logoColor=e6edf3&labelColor=161b22" alt="Rust" />
  <img src="https://img.shields.io/badge/Slint-0d1117?style=flat-square&labelColor=161b22&color=58a6ff" alt="Slint" />
  <img src="https://img.shields.io/badge/slots%20%26%20states-0d1117?style=flat-square&labelColor=161b22&color=30363d" alt="Slots and States" />
  <img src="https://img.shields.io/badge/SQL%20binding%20(planned)-0d1117?style=flat-square&labelColor=161b22&color=30363d" alt="Planned SQL binding" />
</p>

---

### What I Build

- **Offline AI & Retrieval Systems** — self-hosted assistants (`vLLM`, `llama.cpp`, `FastAPI`, `Neo4j`, `DuckDB`, `sentence-transformers`) with real-time PDF/DOCX/XLSX indexing, knowledge graphs, and **MCP** endpoints with RBAC and document tool-calling.
- **Desktop & Workflow Tooling** — 10,000+ line Python platforms (`PyQt6`, `WebSockets`, `SHA-256` versioning) featuring visual node-graph workflow designers, parametric DAG engines (`DuckDB` + `NetworkX`), and `ISO 9001:2015` JSONL audit trails.
- **CAD & Engineering Automation** — scripts for AutoCAD GA/P&ID drawings and 3D budgetary proposal tools so engineers stop doing repetitive drafting by hand.

<details>
<summary><b>How the offline RAG + MCP pipeline fits together</b></summary>

```text
  PDF / DOCX / XLSX ──► watchdog ──► sentence-transformers ──► DuckDB / Neo4j
                                                                     │
  user / tool call ──► FastAPI + MCP (RBAC) ◄────────────────────────┘
                              │
                              ▼
                  local LLM (vLLM / llama.cpp)
```

</details>

<details>
<summary><b>What I'm currently exploring</b></summary>

- Binding visual UI state machines directly to self-hosted SQL queries in **Slint**
- Running fast, reliable 4B–9B quantized models for strict JSON extraction on **6 GB VRAM**
- Replacing brittle spreadsheet workflows with small, auditable desktop tools

</details>

---

### Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,rust,bash,git,linux,fastapi,qt,sqlite,figma,vscode,docker&theme=dark" alt="Tech Stack Icons" />
</p>

---

### Contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ashwinsathish24/ashwinsathish24/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ashwinsathish24/ashwinsathish24/output/github-snake.svg" />
    <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/ashwinsathish24/ashwinsathish24/output/github-snake.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <sub>If you build local-first tools, weird compilers, or Rust UI things — say hi.</sub>
</p>
