<p align="center">
  <img src="banner.svg" alt="DEVILUMEN — Applied AI Engineer &amp; AI Systems Architect" width="100%">
</p>

# Egor R. — Applied AI Engineer & AI Systems Architect

**I design, build, optimize, and evaluate AI systems — from local LLMs and multimodal assistants to intelligent agents and automation.**

> 🆕 **New open-source release: [ACTA — AI Agent Audit Framework](https://github.com/Devilumen/devcore-acta).** Audit what your AI agent *did*, not what it *said*.

### 🧠 Core Expertise

AI Agents · Agent Auditing & Evals · Context Engineering · Agent Memory (RAG & Person-Centric) · Local LLMs & Inference Optimization · Voice & Vision (TTS / STT / Vision) · Automation

### 🔥 Flagship Project — DEVCORE

A local multimodal AI assistant in Telegram: voice, vision, memory of every conversation partner, and tool use. The models, memory, and processing run on a home PC, with no cloud AI.

| Result | What it shows |
| --- | --- |
| First reply **10× faster**: from minutes to seconds on the same GPU | Performance Engineering |
| A **125B MoE model (6B active)** on a single 16 GB GPU, with the experts in system RAM | LLM Optimization |
| **MEMORIA**, memory of every conversation partner with sources and permissions: a story told in another chat recognized **7/10 vs 0/10** | Agent Memory |
| **1,000+ automated tests**, including 113 golden traces of the turn loop | Software Reliability |
| Independent review by a second AI agent: **67 findings, 66 confirmed against the code, none false** | AI-Assisted Development · QA |

📂 [Read the full case study](https://github.com/Devilumen/local-ai-assistant-case-study)

### 🛡 Open Source — ACTA

<a href="https://github.com/Devilumen/devcore-acta"><img src="https://raw.githubusercontent.com/Devilumen/devcore-acta/main/docs/banner.jpg" alt="ACTA — AI Agent Audit Framework. Audit actions. Not answers." width="640"></a>

Your AI agent tells a customer: *"Your refund has been issued."* **ACTA checks whether it actually happened.** It records every tool call the agent makes and holds every word the agent says to the customer against that record — with deterministic checks, not an LLM judge.

| Result | What it shows |
| --- | --- |
| Same 8 scenarios, 3 runs each on a local 125B model: buggy agent **10/24**, fixed agent **24/24** | LLM Evals |
| Caught a live agent **confirming refunds the payment gateway had declined** and **leaking another customer's e-mail** | AI Safety · Reliability |
| **Memory receipts**: catches an agent with long-term memory that **obeys a command hidden in its memory** or passes its own guess off as *"you told me"* | Agent Memory · AI Safety |
| **Deterministic verdicts**: any saved run can be re-checked later, without a GPU or a model | Reproducibility |
| **168 tests**, one dependency, CI on Python 3.10–3.13, Apache-2.0 | Software Engineering |
| Seven rounds of external AI-assisted code review; every finding stays in the tests | AI-Assisted Development · QA |

⭐ [Explore ACTA on GitHub](https://github.com/Devilumen/devcore-acta)

### 📝 Engineering & Research

- **[MEMORIA: Beyond RAG](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/memoria.md)** — person-centric AI memory: the assistant remembers people across chats, knows where each fact came from and where it may be said.
- **[Breaking the Latency Barrier](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/speed.md)** — how the assistant's reply went from minutes to seconds, and which hypotheses the measurements disproved.
- **[Scaling Intelligence, Not Latency](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/moe-on-16gb.md)** — a 5× larger model with 3× faster replies on the same 16 GB GPU.
- **[The Cost of Thinking](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/evaluation.md)** — what model reasoning costs, and how to compare settings fairly: blind LLM judges calibrated against a human.
- **[Humanizing the Machine](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/voice.md)** — local speech synthesis tuned by ear: 6 listening rounds, about 80 variants.
- **[Rebuilding Without Breaking](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/architecture.md)** — cleaning up and rebuilding the core without breaking it: 3,500+ dead lines removed, tests as the safety net.
- **[AI Writes. AI Audits. Human Decides.](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/ai-assisted-workflow.md)** — a process where one AI writes the code, another reviews it, and a human decides.
- **[Staying in Character | Staying on Task](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/prompt-injection-evaluation.md)** — does the assistant keep its character under pressure, and can instructions planted in a search result steer it?
- **[Read the Web. Don't Obey It](https://github.com/Devilumen/local-ai-assistant-case-study/blob/main/docs/cognitio.md)** — how an AI agent reads web pages without taking orders from them: 13× less context, 0 harmful actions in 100 A/B runs.

### 🛠 Tech Stack

C++20 · Python · llama.cpp · Local LLMs (MoE) · RAG & Embeddings · TTS / STT · Telegram (TDLib / Bot API) · Docker · Linux / WSL · SQL · FFmpeg

### 💼 Open to Opportunities

Full-time · Freelance · Contract · Remote

[LinkedIn](https://www.linkedin.com/in/egor-rozhdestvenskiy-163a04430/) · [Upwork](https://www.upwork.com/freelancers/~01fbcdeb19aaa96fbc) · [Contra](https://contra.com/egor_8np13j55) · [develumen@gmail.com](mailto:develumen@gmail.com)
