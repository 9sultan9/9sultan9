# Sultan Al-Dawsari

## AI Forward Deployed Engineer — Applied LLM Systems & Full-Stack Architecture

I take ambiguous operational workflows — the ones with no clean spec — and turn them into deployed Arabic-first AI systems: tool-calling LLM agents, on-premises RAG pipelines, LLM evaluation harnesses, and full-stack products with RTL interfaces, owned from discovery to production.

Based in Riyadh, Saudi Arabia · Open to AI Forward Deployed Engineer / Applied AI roles · Remote and relocation ready

[LinkedIn](https://www.linkedin.com/in/sultan-al-dawsari) · [Portfolio](https://sultanaldawsari.netlify.app) · [Bawwab (live)](https://bawwab.netlify.app) · [AI FDE Stack](https://github.com/stars/9sultan9/lists/ai-fde-stack)

### At a glance

| | |
|---|---|
| **Now** | Building Bawwab, an Arabic regulatory-compliance platform; open to AI FDE roles |
| **Shipped recently** | Bawwab live product · Qyas on-premises RAG sample with Arabic normalization · Bawwab Eval harness with CI gate |
| **Client-facing** | Stakeholder discovery, demos, and DGA-aligned delivery inside a Saudi government center (NCVC) |
| **Strongest at** | Arabic LLM systems, zero-egress deployment, evaluation/guardrails, RTL full-stack delivery |

### Impact & metrics

| Metric | Scope & result |
|---|---|
| **12 months** | Cooperative training as AI Engineer at NCVC — on-premises LLM agent with zero external data egress |
| **18,000+** | Medicines indexed in Prescription AI, with 71% verified image coverage |
| **20–40x** | Search speedup from migrating CSV/JSON data to indexed SQLite |
| **59,000+** | Backend requests served during Prescription AI testing |
| **4** | Public showcase repositories with runnable samples, tests, and passing CI |

### What I do

- Translate ambiguous operational workflows into scoped, deployable AI systems.
- Build LLM agents with tool calling, retrieval, guardrails, and auditability.
- Deploy privacy-sensitive AI on-premises with local models and zero external data egress.
- Evaluate LLM reliability with regression suites, hallucination checks, and structured test cases.
- Ship the full product: discovery, UX/UI, frontend, backend, database, and deployment.

### Featured work

#### [Bawwab](https://github.com/9sultan9/bawwab) — Saudi Regulatory Intelligence & Compliance Platform

Arabic RTL SaaS platform for Saudi regulatory compliance across Labor Law, PDPL, and ZATCA e-invoicing. Computes compliance health scores, active violations, financial exposure, and deadline alerts, with a Claude-powered compliance advisor, scenario simulator, and Python evaluation harness.

**Stack:** Next.js · TypeScript · PostgreSQL · Prisma · Claude API · Python · Tailwind CSS · shadcn/ui

#### [Qyas](https://github.com/9sultan9/qyas) — On-Premises RAG for DGA Compliance

Zero-egress RAG system that maps Digital Government Authority standards and institutional records into structured compliance documentation. Runs locally with Qwen through Ollama and Chroma vector search, with a multi-tenant architecture and per-tenant PostgreSQL schema isolation.

**Stack:** FastAPI · Next.js · PostgreSQL · Chroma · Ollama/Qwen · Docker · AWS

#### [Prescription AI](https://github.com/9sultan9/prescription-ai) — Bilingual Clinical OCR & Medication Intelligence

Arabic/English medication platform combining Tesseract OCR and LLM extraction over 18,000+ indexed medicines. Migrated CSV/JSON data to indexed SQLite, improving search performance by 20–40x.

**Stack:** Python · Flask · SQLite · Tesseract OCR · Groq LLaMA · Hugging Face

#### [Bawwab Eval](https://github.com/9sultan9/bawwab-eval) — LLM Evaluation Harness for Arabic Regulatory Compliance

Deterministic checks, LLM-as-judge scoring, and hallucination detection for a Saudi regulatory-compliance advisor, with CI-gateable reports. The repository publishes a sanitized runnable sample: synthetic Arabic cases across Labor Law, PDPL, and ZATCA, a generated evaluation report, and a passing CI gate.

**Stack:** Python · Anthropic Claude API · LLM-as-judge · Regression testing · GitHub Actions

I also write about evaluation practice — see the discussion [How should Arabic regulatory LLM advisors be evaluated?](https://github.com/9sultan9/bawwab/discussions/3).

### Patterns I use in deployed AI systems

Client and employer code stays private; these are the general approaches, with sanitized runnable samples in the repositories above.

- **Deterministic first, LLM second.** Scores, violations, and deadlines are computed by rules over structured state; the model explains and recommends, it never decides outcomes. Every number stays reproducible and auditable. ([Bawwab architecture](https://github.com/9sultan9/bawwab/blob/main/docs/architecture.md))
- **Grounding with a refusal path.** Retrieval answers cite their source chunks, and the system refuses with an escalation path when evidence is insufficient instead of improvising. ([Qyas retrieval sample](https://github.com/9sultan9/qyas))
- **Evaluation as a release gate.** Deterministic checks, LLM-as-judge scoring, and hallucination flags run in CI; a reliability regression blocks the release. ([Bawwab Eval](https://github.com/9sultan9/bawwab-eval))
- **Zero-egress by design.** For government data, local models (Qwen via Ollama), tenant-isolated storage, and no external calls — privacy as architecture, not policy text.
- **Arabic orthography is a retrieval problem.** Hamza/teh-marbuta variation silently breaks matching in Saudi corpora, so normalization is part of indexing, with tests. ([Qyas PR #3](https://github.com/9sultan9/qyas/pull/3))

### Experience

#### **NCVC** — *AI Engineer / Digital Transformation Specialist (Cooperative Training)*

*Jun 2025 – Jun 2026 · Riyadh, Saudi Arabia*

- Deployed an on-premises tool-calling LLM agent for internal document retrieval and workflow automation, with zero external data egress.
- Built enterprise RAG pipelines over policy and procurement corpora (Python, LangChain, vector search).
- Operationalized LLM evaluation and guardrail suites before production release, including AI-assisted procurement/vendor proposal evaluation.
- Ran stakeholder discovery and demos; aligned delivery with DGA Digital Maturity standards.

### Technical toolkit

**AI / LLM:** LLM agents · Tool calling · RAG · LangChain · Embeddings · Vector search · Chroma · LLM evaluation · Prompt engineering · OCR pipelines · OpenAI API · Anthropic Claude API · Ollama · Qwen

**Backend:** Python · FastAPI · Flask · Node.js · REST APIs · SQL · Multi-tenant architecture

**Frontend:** TypeScript · JavaScript · React · Next.js · Tailwind CSS · shadcn/ui · RTL Arabic interfaces · Figma

**Data & infrastructure:** PostgreSQL · SQLite · Prisma · Docker · AWS · Linux · Git/GitHub · On-premises deployment

**Enterprise delivery:** Technical discovery · Stakeholder demos · Data privacy & governance · Air-gapped AI · DGA standards · Workflow automation

### Education & credentials

- B.Sc. Computer & Information Sciences (Applied Information Systems), King Saud University, 2026
- AWS AI Career Accelerator, 2026
- Cisco Data Science · Cisco Cybersecurity
- InterMission UI/UX Design Track, 2026

### Languages

Arabic (native) · English (professional)

### Work with me

Open to **AI Forward Deployed Engineer** and **Applied AI Engineer** roles — Saudi enterprise/government teams, remote, or relocation. I embed with the team, scope where AI actually fits, and ship it inside your constraints: privacy, Arabic, and auditability included.

[LinkedIn](https://www.linkedin.com/in/sultan-al-dawsari) · [Portfolio](https://sultanaldawsari.netlify.app) · [Bawwab (live)](https://bawwab.netlify.app)
