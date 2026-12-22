<h1 align="center">Dr. Mohammad Reza Eidi</h1>
<p align="center"><strong>Founder of Yasora Labs · AI &amp; Agentic Software Engineering</strong></p>
<p align="center">Software Architecture | Multi-Agent Systems | Product Engineering | Intelligent Automation</p>
<p align="center">
  <a href="https://github.com/Yasora-Labs">Yasora Labs</a> ·
  <a href="#selected-case-studies">Case Studies</a> ·
  <a href="#engineering-methodology">Methodology</a> ·
  <a href="#lets-build-something-meaningful">Collaborate</a>
</p>

> **From Complex Ideas to Reliable Software Products.**

I am a software engineering professional with a PhD in Physics (quantum physics) and a background in scientific computing and enterprise software development.

Through **[Yasora Labs](https://github.com/Yasora-Labs)** — an independent software engineering initiative — I turn complex ideas into structured software products using software architecture, intelligent automation, specification-driven implementation, and coordinated multi-agent workflows.

My work centers on engineering rigor rather than ad-hoc prompting: clear requirements, bounded task ownership, independent technical review, automated testing, and human-led acceptance. I focus on building software that is useful, maintainable, privacy-conscious, and verifiable.

---

## What I Can Help You Build

| Capability | Client Outcome |
| --- | --- |
| **Custom software products** | Translate ambiguous product concepts into scoped specifications, clean architectures, and testable deliverables. |
| **Web and cross-platform applications** | Build responsive, accessible, multilingual (LTR/RTL) interfaces across desktop, web, and mobile platforms. |
| **AI agents and multi-agent systems** | Design coordinator/worker workflows with explicit task ownership, isolated workspaces, and human approval gates. |
| **Intelligent workflow automation** | Replace fragile manual steps with auditable local-first scripts, pipelines, and API integrations. |
| **Developer tools and engineering infrastructure** | Create practical CLI utilities, coordination ledgers, test harnesses, and reproducible build/backup pipelines. |
| **Software architecture and integration** | Define maintainable component boundaries, data contracts, local-first storage, and safe third-party integrations. |
| **AI development governance** | Establish repository rules, scope audits, context handovers, license checks, and verification gates for AI-assisted teams. |
| **Scientific and computational software** | Apply numerical modeling, signal processing, and reproducible research practices to technically demanding problems. |

---

## Engineering Methodology

AI agents accelerate implementation; architectural judgment, quality standards, and final acceptance remain human-led.

```mermaid
flowchart LR
    A["Product Vision"] --> B["Requirements"]
    B --> C["Architecture & Specs"]
    C --> D["Agent Orchestration"]
    D --> E["Controlled Implementation"]
    E --> F["Independent Review"]
    F --> G["Automated Testing"]
    G --> H["Security & Quality Checks"]
    H --> I["Human Acceptance"]
    I --> J["Verified Delivery"]
```

- **Specification before code:** Requirements, constraints, and acceptance criteria are defined upfront so every change is verifiable.
- **Controlled isolation:** Concurrent work uses scoped ownership, Git worktrees, and non-destructive history handling to prevent conflicts.
- **Evidence-based readiness:** Automated tests, reproducible builds, and human review determine what ships — never prompt output alone.

---

## Selected Case Studies

*Note: Repository paths for YasForma and YasGuard were formerly `Yasora-Markdown-Studio` and `yasora-agentguard` (GitHub redirects preserved). Upstream projects, licenses, and contributors are credited in each repository.*

### 1. [YasGuard](https://github.com/Yasora-Labs/YasGuard) — Multi-Agent Coordination Ledger
- **Problem & purpose:** Coding agents working in parallel can silently overwrite files, duplicate tasks, or leave unverified changes.
- **Engineering challenge:** Prevent conflicting edits and preserve an auditable change trail locally, without heavy infrastructure or false security claims.
- **Solution & approach:** A lightweight local-first Python/SQLite coordination ledger supporting task claims, scope-overlap checks, Git working-tree audits, and review logs.
- **Verified capabilities & maturity:** Open source · MIT · Runnable baseline with automated unit tests and Factory Droid `audit` contribution (advisory coordination safeguards, not an OS sandbox). Stage 1 coordination enhancements (task leases, fencing tokens, append-only event receipts, committed-diff audits) are under local review prior to reconciliation.

### 2. [YasMemora](https://github.com/Yasora-Labs/YasMemora) — Offline-First Spaced Repetition
- **Problem & purpose:** Language learners need dependable, privacy-respecting study tools that work offline without locking personal review history behind a cloud service.
- **Engineering challenge:** Deliver cross-platform usability, lightweight optional content packages, and safe local data handling while preserving upstream compatibility.
- **Solution & approach:** Built on the open-source **Etude** project with responsive UI refinements, localization, and local encrypted folder sync on desktop.
- **Verified capabilities & maturity:** Open source · AGPL-3.0 · Active development; desktop encrypted folder sync available (no live Android cloud sync).

### 3. [YasForma](https://github.com/Yasora-Labs/YasForma) — Local Document Conversion Studio
- **Problem & purpose:** Turning office documents, PDFs, and web pages into clean, editable Markdown typically pushes private files through third-party cloud converters.
- **Engineering challenge:** Provide a practical desktop and mobile workflow while keeping conversion local-first, clearly separating desktop and Android capabilities, and tracking transitive licenses.
- **Solution & approach:** Cross-platform studio powered by Microsoft's **MarkItDown** on desktop with batch conversion queue, Markdown preview/editor, opt-in local Ollama hook (disabled by default), and a separate lightweight Android converter.
- **Verified capabilities & maturity:** Open source · MIT · Alpha; automated Python unit tests, macOS arm64 conversion smoke tests, DMG packaging, and Android debug APK builds verified. Native Windows x64 / macOS Intel / Linux amd64 builds, code signing/notarization, physical-device checks, and trademark review remain pending.

### 4. YasNava — Cross-Platform Media Application
- **Problem & purpose:** Delivering a consistent, responsive, multilingual media playback experience across desktop web, mobile, tablet, and TV surfaces.
- **Engineering challenge:** Maintaining playback compatibility, shared UI parity, RTL/LTR localization, and profile security across disparate runtime environments.
- **Solution & approach:** Independent commercial product built around a shared web core synchronized to native clients, verified through emulator, browser, and regression test matrices.
- **Verified capabilities & maturity:** Commercial · Private source code; public issue tracking and support at [Yasora-Labs/YasNava-Support](https://github.com/Yasora-Labs/YasNava-Support).

### 5. YasCareer — Privacy-Conscious Job Discovery Workflow
- **Problem & purpose:** Job search workflows often scatter CVs, bookmarks, match criteria, and application drafts across disconnected tools and third-party trackers.
- **Engineering challenge:** Keep personal career data local-first while combining authorized job feeds, explainable scoring, factual draft preparation, and strict human confirmation gates.
- **Solution & approach:** Local-first SQLite and FastAPI workspace with deterministic matching, bounded background queue, responsive dark/light interface, and explicit confirmation before any external action.
- **Verified capabilities & maturity:** Private MVP in active development (not presented as a finished public product).

### 6. Scientific Computing & Research Foundations
- **[FFT-HHG-Python](https://github.com/mreidi/FFT-HHG-Python)** — Python scripts for FFT analysis of high-harmonic generation (reproducible numerical post-processing).
- **[FFT-HHG-Fortran](https://github.com/mreidi/FFT-HHG-Fortran)** — Fortran implementation of FFT workflows for high-harmonic generation simulations.
- **[Traffic-Jam](https://github.com/mreidi/Traffic-Jam)** — Earlier public software modeling repository.

---

## Skills, Methodology & Tooling

| Category | Details |
| --- | --- |
| **Directly practiced languages** | Python, modern Fortran, Bash/shell scripting, ABAP (scientific computing, numerical modeling, HPC, and enterprise software). |
| **Technologies in AI-assisted projects** | JavaScript, TypeScript, Node.js, Java/Android environments, web/PWA stacks, SQLite, REST APIs, and cross-platform packaging (used via coordinated AI-assisted workflows rather than claimed as equivalent standalone mastery). |
| **AI engineering methods** | Specification-driven development, multi-agent orchestration, context engineering, agent harness design, scope auditing, and human-in-the-loop acceptance. |
| **Engineering & QA tooling** | Git, Git worktrees, GitHub Actions, Docker, Playwright, Maestro, Android SDK/ADB, emulators, n8n, macOS/Linux. |
| **AI & coordination stack** | Orca, Claude Code, OpenAI Codex, ChatGPT, Google Antigravity, Gemini, GitHub Copilot, Factory Droid, MCP, OpenSpec, Serena, Context7, RTK. |
| **Experimental & exploration** | Local LLM workflows (including Ollama) for strictly opt-in, privacy-preserving assistance. |

---

## Let's Build Something Meaningful

I am open to discussing software product ideas, agentic AI solutions, intelligent automation, developer tooling, and engineering collaborations.

If you have a complex software challenge or a product concept, let's explore how to turn it into a structured, practical, verifiable solution.

Explore active public work on **[GitHub (@Yasora-Labs)](https://github.com/Yasora-Labs)** *(a dedicated public business contact channel will be added here once approved).*
