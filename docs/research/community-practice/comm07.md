# Community Dimension 07: Open-Source Legal AI, Legal Memory & Document Intelligence Projects on GitHub (Global & China, 2024–2026)
# 社区维度 07：GitHub 开源法律 AI、法律记忆与文档智能项目全景（全球与中国，2024–2026）

**Research Date**: 2026-12-28  
**Scope**: Empirical audit of GitHub open-source legal AI, document intelligence, local-first RAG, and evidence-grounding repositories across Global (EN) and China (CN) ecosystems (2024–2026). All repository star counts, licenses, and last-push timestamps were verified live via the GitHub API on 2026-12-27.

---

## Executive Snapshot: What Survived vs. What Stalled (2024–2026)

| Category | Representative Repos | Verified Stars (2026-12-27) | Last Push | Status | Why It Won or Stalled |
| :--- | :--- | ---: | :--- | :--- | :--- |
| **Vertical Legal Document & Workflow Infra** | `Open-Source-Legal/OpenContracts`, `jhpyle/docassemble` | 1,593 / 1,028 | 2026-12-27 / 2026-12-24 | **Active** | Solves deterministic workflow & layout-faithful citation grounding; does not bet on fine-tuned model weights. |
| **Practitioner Agent-Skill Toolkits (CN)** | `MiaoQichuan/new-litigation-visualization` (把法律画出来) | 212 | 2026-12-23 | **Active** | Built by a practicing Chinese litigator; offline scripts, verbatim source anchoring, zero-code Claude/DeepSeek harness. |
| **Horizontal Local-First RAG & PDF Parsing** | `open-webui`, `ragflow`, `MinerU`, `anything-llm` | 162.2k / 96.0k / 87.0k / 69.7k | 2026-12-24 – 12-27 | **Hyper-Active** | Absorbed the vast majority of real law-firm self-hosting demand (privacy + scanned PDF parsing), but lacks legal-native memory. |
| **Academic Chinese Legal-LLM Fine-Tunes** | `ChatLaw`, `LaWGPT`, `LAW-GPT`, `lawyer-llama`, `DISC-LawLLM` | 7,658 / 6,051 / 1,197 / 1,005 / 964 | 2024-05 – 2025-05 | **Stalled / Abandoned** | Paper-driven fine-tunes on 2023–2024 base weights (LLaMA/ChatGLM/InternLM); obsolete once frontier models + RAG surpassed static legal SFT. |
| **2026 Deterministic Grounding Frontier** | `regulated-rag`, `groundmark`, `evidence-bound-document-extraction` | 0 – 4 | 2026-05 – 2026-09 | **Emerging** | Low stars, high architectural signal: code-enforced citation binding, Smith-Waterman BBox alignment, and refusal-on-missing-evidence. |

---

## Evidence Cards

### Evidence Card 01: OpenContracts — Programmable Legal Citation Graph & MCP Backend
- **Claim**: `Open-Source-Legal/OpenContracts` is the strongest surviving open-source vertical legal document intelligence backend (1,593 stars, 207 forks, MIT, pushed 2026-12-27), succeeding because it treats human PDF bounding-box annotations as ground truth and exposes a version-controlled citation graph over GraphQL, REST, and MCP rather than acting as a generic PDF chat wrapper.[^1]
- **Community/Platform**: GitHub (`Open-Source-Legal/OpenContracts`, Global LegalTech Open Source)
- **Workflow Stage**: Document Ingestion, Contract Review, Annotation, Structured Extraction, Multi-Document Corpus Management
- **Complexity Type**: Essential (multi-page legal clause layout, fine-grained permissions, verifiable citation graphs) + Accidental (bridging PDF coordinate layers to LLM agent tools)
- **Practicality Assessment**: **High (Production-Viable Backend, Heavy Deployment)**. Actively maintained with real unit test coverage, Dockerized Django/React stack, Docling/PAWLS-derived coordinate mapping, and a native MCP server. However, it is a developer-oriented enterprise stack (Django + Postgres + Celery + React), too heavy for a solo lawyer to install without engineering support.
- **Memory Failure Mode**: Solves **single-corpus citation amnesia** via version-controlled corpuses ("git for the citation graph"), but still requires manual corpus curation and lacks longitudinal cross-matter lawyer memory (e.g., remembering a lawyer's personal drafting preferences, prior client negotiation redlines, or judge tendencies across separate cases).
- **Source**: GitHub Repository Metadata & README (`Open-Source-Legal/OpenContracts`)
- **URL**: https://github.com/Open-Source-Legal/OpenContracts
- **Date**: 2026-12-27 (last commit verified)
- **Verbatim Excerpt**:
  > "Point OpenContracts at a repository of contracts, filings or statutes and get a programmable citation graph — parsing, permissions, human annotation, structured extraction, AI agents, and a built-in MCP server... Same graph, three surfaces: a GraphQL + REST API for your apps, a Model Context Protocol server for your agents, and a React UI for your team."
- **Confidence**: High

---

### Evidence Card 02: Docassemble — Decade-Long Survival via Deterministic Legal Workflows
- **Claim**: `jhpyle/docassemble` (1,028 stars, 330 forks, MIT, pushed 2026-12-24) remains one of the most durable open-source legal tech repositories in history—not because of AI hype, but because it solves deterministic legal intake, guided interviews, and court-compliant document assembly with real-world integrations (LegalServer, court form suites).[^2]
- **Community/Platform**: GitHub (`jhpyle/docassemble`, Access-to-Justice & Legal Aid Engineering Community)
- **Workflow Stage**: Client Intake, Guided Fact-Gathering Interviews, Deterministic Document Assembly (Court Forms & Pleadings)
- **Complexity Type**: Essential (conditional legal logic, jurisdictional court form formatting, deterministic compliance)
- **Practicality Assessment**: **Very High (Battle-Tested in Courts & Legal Aid)**. Widely deployed in US legal aid organizations and courts. Its steep YAML/Python authoring curve limits direct adoption by non-technical lawyers, which keeps its user base concentrated in legal-ops teams and lawyer-programmers.
- **Memory Failure Mode**: **Rigid Schema / Zero Unstructured Memory**. Docassemble excels at structured interview state, but cannot natively ingest messy unstructured litigation dossiers (scanned PDFs, chat logs, bank statements) or dynamically recall evolving case facts across months of litigation.
- **Source**: GitHub Repository Metadata & Official Project Description (`jhpyle/docassemble`)
- **URL**: https://github.com/jhpyle/docassemble
- **Date**: 2026-12-24 (last commit verified)
- **Verbatim Excerpt**:
  > "A free, open-source expert system for guided interviews and document assembly, based on Python, YAML, and Markdown."
- **Confidence**: High

---

### Evidence Card 03: ChatLaw — High-Star Academic Chinese Legal LLM That Stalled Post-Paper
- **Claim**: `PKU-YuanGroup/ChatLaw` accumulated **7,658 stars** and 620 forks on GitHub during the 2023–2024 legal LLM wave (releasing ChatLaw-13B and ChatLaw2-MoE 4x7B on InternLM), yet has had **zero repository pushes since 2025-01-04**, illustrating how academic model-centric legal repos stall once papers are published and labs pivot to newer domains.[^3]
- **Community/Platform**: GitHub (`PKU-YuanGroup/ChatLaw`, Chinese Academic NLP / Legal AI Community)
- **Workflow Stage**: General Legal Q&A & Statute Consultation (Academic Demo)
- **Complexity Type**: Accidental (fine-tuning bespoke 7B–13B weights to memorize static Chinese statutes rather than grounding frontier models in live case files)
- **Practicality Assessment**: **Low (Stalled / Obsolete for 2026 Practice)**. Under AGPL-3.0, tied to 2023–2024 base architectures (Ziya-LLaMA-13B, InternLM MoE), with no document workspace, no PDF evidence ingestion, and no active maintenance as the lab pivoted to video generation (`Open-Sora-Plan`).
- **Memory Failure Mode**: **Parametric Memory Decay & Zero Matter State**. Baking statutes into model weights guarantees rapid staleness when Chinese laws or judicial interpretations amend, while stateless single-turn/short-turn chat offers zero persistent case-file memory or verifiable evidence citations.
- **Source**: GitHub Repository Metadata & README (`PKU-YuanGroup/ChatLaw`)
- **URL**: https://github.com/PKU-YuanGroup/ChatLaw
- **Date**: 2025-01-04 (last commit verified 2026-12-27)
- **Verbatim Excerpt**:
  > "Chatlaw: A Large Language Model-based Multi-Agent Legal Assistant Enhanced by Knowledge Graph and Mixture-of-Experts... ChatLaw2-MoE — Latest Version: Based on the InternLM architecture with a 4x7B Mixture of Experts (MoE) design."
- **Confidence**: High

---

### Evidence Card 04: LaWGPT, LAW-GPT & Lawyer-LLaMA — The 2023–2024 Fine-Tune Graveyard
- **Claim**: The first wave of Chinese open-source legal LLMs—`pengxiao-song/LaWGPT` (6,051 stars, last push 2024-06-11), `LiuHC0428/LAW-GPT` (1,197 stars, last push 2024-05-13), and `AndrewZhe/lawyer-llama` (1,005 stars, last push 2024-08-28)—collectively garnered **8,250+ stars** by LoRA-tuning Chinese-LLaMA/ChatGLM on bar-exam and judgment corpora, yet **all three have been completely inactive for over 2 years**.[^4]
- **Community/Platform**: GitHub (Chinese Open-Source LLM Community)
- **Workflow Stage**: Judicial Exam Q&A, Basic Legal Concept Consultation
- **Complexity Type**: Accidental (domain vocabulary expansion and static SFT on 6B–7B models that general frontier models like DeepSeek/Qwen2.5/Claude quickly outclassed)
- **Practicality Assessment**: **Very Low (Historical Artifact)**. None of these repositories provide document parsing, contract redlining, evidence timelines, or local case management. Despite massive star counts from 2023 hype, practicing lawyers cannot use them in real engagements.
- **Memory Failure Mode**: **Stateless Q&A & Hallucinated Statute Retrieval**. Optimizing for bar-exam benchmark accuracy trains models to sound authoritative without a closed-world document boundary, leading to fabricated citations and total inability to track multi-document factual contradictions.
- **Source**: GitHub Repository Metadata & README (`pengxiao-song/LaWGPT`, `LiuHC0428/LAW-GPT`, `AndrewZhe/lawyer-llama`)
- **URL**: https://github.com/pengxiao-song/LaWGPT
- **Date**: 2024-06-11 (last commit verified 2026-12-27)
- **Verbatim Excerpt**:
  > "该系列模型在通用中文基座模型（如 Chinese-LLaMA、ChatGLM 等）的基础上扩充法律领域专有词表、大规模中文法律语料预训练... 在此基础上，构造法律领域对话问答数据集、中国司法考试数据集进行指令精调"
- **Confidence**: High

---

### Evidence Card 05: DISC-LawLLM — Legal Syllogism Reasoning Without Practitioner Workflow
- **Claim**: Fudan University's `FudanDISC/DISC-LawLLM` (964 stars, Apache-2.0, last push 2025-05-27) introduced a valuable domain abstraction—Legal Syllogism (法律三段论) instruction tuning paired with an external retrieval module and `DISC-Law-Eval` benchmark—yet also stalled in mid-2025 after completing its academic release cycle.[^5]
- **Community/Platform**: GitHub (`FudanDISC/DISC-LawLLM`, Fudan-DISC Lab)
- **Workflow Stage**: Legal Reasoning, Statute-Grounded Q&A, Benchmark Evaluation
- **Complexity Type**: Essential (structured legal syllogism reasoning: major premise statute + minor premise facts → legal conclusion)
- **Practicality Assessment**: **Medium-Low (Valuable Evaluation/Dataset Reference, Non-Viable Product)**. While `DISC-Law-SFT` and `DISC-Law-Eval` remain useful open benchmarks, the repo provides model weights and research scripts rather than an interactive document workspace or Word/PDF delivery loop for lawyers.
- **Memory Failure Mode**: **Benchmark-Optimized Single-Turn Reasoning**. Real legal cases do not arrive as clean 500-character syllogism prompts; facts are scattered across 300-page PDFs, WeChat screenshots, and amended contracts that evolve over months.
- **Source**: GitHub Repository Metadata & README (`FudanDISC/DISC-LawLLM`)
- **URL**: https://github.com/FudanDISC/DISC-LawLLM
- **Date**: 2025-05-27 (last commit verified 2026-12-27)
- **Verbatim Excerpt**:
  > "DISC-LawLLM 是一个旨在为用户提供专业、智能、全面的法律服务的法律领域大模型，由复旦大学数据智能与社会计算实验室 (Fudan-DISC) 开发并开源。"
- **Confidence**: High

---

### Evidence Card 06: RAGFlow — Horizontal Deep Document Parsing Absorbs Law-Firm RAG Demand
- **Claim**: `infiniflow/ragflow` (95,959 stars, 11,752 forks, Apache-2.0, pushed 2026-12-27) has become a primary de facto open-source RAG engine for Chinese and global law firms self-hosting contract and evidence knowledge bases because its "Deep Document Understanding" (DeepDoc) natively parses scanned PDFs, complex tables, and multi-column layouts with visual bounding-box citations.[^6]
- **Community/Platform**: GitHub (`infiniflow/ragflow`, Global & China Enterprise RAG / LegalTech Community)
- **Workflow Stage**: Unstructured Document Ingestion, Contract & Evidence Knowledge Base Search, Citation-Grounded Q&A
- **Complexity Type**: Essential (accurately parsing messy scanned contracts, tables, and multi-level clauses without losing spatial provenance)
- **Practicality Assessment**: **Very High (Production Context Infrastructure)**. Active daily commits, Apache-2.0 commercial-friendly license, native support for local Ollama/vLLM models, and visual citation previews. Frequently paired with Dify (for workflow orchestration) in law-firm internal deployments.
- **Memory Failure Mode**: **Chunk-Level Retrieval Without Legal Entity/Timeline Memory**. RAGFlow excels at retrieving isolated text chunks with bounding boxes, but lacks native legal data models—it does not maintain a unified case timeline, track party/obligation state across contract amendments, or detect factual contradictions between Plaintiff's Exhibit A and Defendant's Exhibit B.
- **Source**: GitHub Repository Metadata & LegalTech Deployment Analyses (`infiniflow/ragflow`)
- **URL**: https://github.com/infiniflow/ragflow
- **Date**: 2026-12-27 (last commit verified)
- **Verbatim Excerpt**:
  > "RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure."
- **Confidence**: High

---

### Evidence Card 07: AnythingLLM & Open WebUI — Local-First Privacy Gateways for Solo & Boutique Lawyers
- **Claim**: `Mintplex-Labs/anything-llm` (69,689 stars, MIT, pushed 2026-12-24) and `open-webui/open-webui` (162,239 stars, custom branding license for >50 users, pushed 2026-12-25) are the dominant local-first frontends lawyers adopt to enforce attorney-client privilege via Ollama + local vector stores (LanceDB/ChromaDB), using per-workspace isolation to prevent cross-client data bleed.[^7]
- **Community/Platform**: GitHub (`Mintplex-Labs/anything-llm`, `open-webui/open-webui`, Local-First AI & Legal Privacy Communities)
- **Workflow Stage**: Confidential Document Q&A, Air-Gapped Local Inference, Matter-Isolated Workspaces
- **Complexity Type**: Accidental (zero-friction desktop setup and workspace isolation so solo lawyers do not have to configure Docker/Python stacks to preserve privilege)
- **Practicality Assessment**: **Very High for Privacy & Onboarding; Medium-Low for Deep Legal Workflows**. AnythingLLM's native Mac/Windows/Linux desktop app removes deployment friction completely. However, both platforms remain horizontal chat interfaces—lacking Word Track Changes redlining, PDF bounding-box highlighting, and structured evidence matrices.
- **Memory Failure Mode**: **Siloed Workspace Amnesia & Naive Chunking**. Isolating each client into a separate workspace protects confidentiality, but creates hard amnesia across the lawyer's own career knowledge (playbooks, winning arguments, reusable clause libraries), while standard text chunking loses exact page/line provenance on complex filings.
- **Source**: GitHub Repository Metadata & README (`Mintplex-Labs/anything-llm`)
- **URL**: https://github.com/Mintplex-Labs/anything-llm
- **Date**: 2026-12-24 (last commit verified)
- **Verbatim Excerpt**:
  > "Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience... Chat with your docs. Automate complex workflows with AI Agents. Hyper-configurable, multi-user ready, battle-tested—and runs locally by default with zero setup friction."
- **Confidence**: High

---

### Evidence Card 08: MinerU — The Open-Source PDF/Scanned-Dossier Backbone in China's Legal Stack
- **Claim**: `opendatalab/MinerU` (86,991 stars, 7,098 forks, pushed 2026-12-27) has emerged as the standard open-source preprocessing engine inside Chinese legal AI toolchains for converting scanned court dossiers (卷宗), stamped contracts, and multi-page evidence PDFs into structured Markdown/JSON with layout preservation.[^8]
- **Community/Platform**: GitHub (`opendatalab/MinerU`, OpenDataLab & Chinese LegalTech Developer Community)
- **Workflow Stage**: Document Ingestion, OCR, Complex PDF/Office Layout-to-Markdown/JSON Conversion
- **Complexity Type**: Essential (Chinese court dossiers are notoriously hostile: crooked scans, red official seals obscuring text, nested tables, handwritten exhibits)
- **Practicality Assessment**: **Very High (Essential Upstream Component)**. Widely embedded inside Chinese legal skill suites (e.g., `awesome-legal-ai-zh` ecosystem) and local RAG pipelines. Not a standalone lawyer product, but solves the #1 garbage-in-garbage-out bottleneck of Chinese litigation AI.
- **Memory Failure Mode**: **Upstream Parsing Without Downstream Verification**. High-accuracy OCR/layout conversion still requires a downstream coordinate-binding layer (`[p.N]` + BBox) so that every downstream claim in a timeline or brief remains clickably anchored to the original scanned page.
- **Source**: GitHub Repository Metadata (`opendatalab/MinerU`)
- **URL**: https://github.com/opendatalab/MinerU
- **Date**: 2026-12-27 (last commit verified)
- **Verbatim Excerpt**:
  > "Transforms complex documents like PDFs and Office docs into LLM-ready markdown/JSON for your Agentic workflows."
- **Confidence**: High

---

### Evidence Card 09: New Litigation Visualization (把法律画出来) — 2026 Practitioner-Built Local Legal Agent Skills
- **Claim**: `MiaoQichuan/new-litigation-visualization` (212 stars, 26 forks, AGPL-3.0, pushed 2026-12-23) represents a major 2026 paradigm shift in Chinese open-source legal AI: instead of training a custom LLM or building a heavy SaaS clone, a practitioner packaged **8 litigation-visualization Agent Skills** (timeline, legal relationship graph, chronology table, trial confrontation matrix, clickable-to-source case dashboard) that run offline via local scripts on Claude Code / DeepSeek harnesses with strict verbatim source anchoring ("照录原文、每项可追溯、脚本算图、不联网").[^9]
- **Community/Platform**: GitHub (`MiaoQichuan/new-litigation-visualization`, Chinese Litigation Lawyers & Agent-Skills Community)
- **Workflow Stage**: Fact Chronology, Evidence Mapping, Trial Preparation, Courtroom Visualization & Case Dashboarding
- **Complexity Type**: Essential (transforming raw judgments, pleadings, contracts, bank transfers, and chat logs into court-ready visual exhibits where every fact links back to verbatim source text)
- **Practicality Assessment**: **High (Directly Usable by Tech-Forward Litigators)**. Zero cloud dependency for rendering ("脚本都在您自己的电脑上跑"), produces actual court-ready deliverables (Word chronologies, Excel master tables, A4 issue summaries, interactive dashboards), and piggybacks on frontier AI assistants rather than fighting the foundation-model race.
- **Memory Failure Mode**: **Session-Bound Skill Execution**. Running as stateless Agent Skills on top of a coding/chat harness solves single-case visualization brilliantly, but does not provide a persistent, incrementally updated multi-month case memory database as new discovery exhibits, court rulings, and opposing briefs arrive over a 12-month lawsuit.
- **Source**: GitHub Repository Metadata & README (`MiaoQichuan/new-litigation-visualization`)
- **URL**: https://github.com/MiaoQichuan/new-litigation-visualization
- **Date**: 2026-12-23 (last commit verified)
- **Verbatim Excerpt**:
  > "新诉讼可视化是一套给诉讼律师用的 AI 技能，共八个模块。把判决书、起诉状、合同、转账记录、聊天记录交给您平时用的 AI 助手，用中文说一句要什么，就能拿到时间轴、法律关系图、大事记、庭审对抗图、统计图、课件，或者一张每个事实都能点回原文的案件看板。不用写代码，脚本都在您自己的电脑上跑。"
- **Confidence**: High

---

### Evidence Card 10: 2026 Deterministic Grounding Frontier — Code-Enforced Citations & BBox Alignment
- **Claim**: A new 2026 cohort of niche open-source repos—`RZ-Logic/regulated-rag` (MIT, pushed 2026-05-09), `populationgenomics/groundmark` (MIT, pushed 2026-05-21), and `LucidPaths/evidence-bound-document-extraction` (AGPL-3.0, pushed 2026-09-18)—demonstrates the emerging engineering consensus for regulated document intelligence: **citation grounding, refusal-on-missing-evidence, and PDF bounding-box alignment must be enforced by deterministic code gates (e.g., Smith-Waterman alignment + pypdfium2/PyMuPDF coordinates + SHA-256 receipts), never by prompt instructions alone**.[^10]
- **Community/Platform**: GitHub (`RZ-Logic/regulated-rag`, `populationgenomics/groundmark`, `LucidPaths/evidence-bound-document-extraction`, Regulated AI & Document Grounding Engineers)
- **Workflow Stage**: Evidence Verification, Citation Grounding, Audit-Ready Extraction, Refusal Enforcement
- **Complexity Type**: Essential (eliminating silent hallucinations in high-stakes regulated/legal work via cryptographic and coordinate-level verification)
- **Practicality Assessment**: **Early / Architectural Reference (0–4 stars each)**. These are focused architectural proofs-of-concept rather than end-user applications, but their primitives (deterministic refusal gates, character-offset/BBox alignment, replayable extraction receipts) solve the exact trust barrier that kills generic legal RAG products.
- **Memory Failure Mode**: **Prompt-Only Grounding Illusion**. As `regulated-rag` explicitly diagnoses, instructing an LLM to "cite its sources" is a soft prompt suggestion that fails silently under long context; without deterministic code-level verification of retrieved chunk IDs and exact PDF spans, legal memory silently corrupts over multi-step reasoning.
- **Source**: GitHub Repository Metadata & README (`RZ-Logic/regulated-rag`, `populationgenomics/groundmark`, `LucidPaths/evidence-bound-document-extraction`)
- **URL**: https://github.com/RZ-Logic/regulated-rag
- **Date**: 2026-05-09 / 2026-09-18 (verified 2026-12-27)
- **Verbatim Excerpt**:
  > "'The model is instructed to cite its sources' is a prompt. 'The model returns claims structurally bound to retrieved chunk IDs and the system refuses if any cited ID was not in the retrieved set' is a deterministic check."
- **Confidence**: High

---

## Why Most Open-Source Legal Repos Stay Academic — And How Lawyer Piggy Breaks Out

### Why Most Open-Source Legal Repos Stay Academic (and Die Within 18 Months)
1. **The "Fine-Tune Trap" (Model-Centric Instead of Workflow-Centric)**: The highest-starred Chinese legal repos (`ChatLaw` 7.7k, `LaWGPT` 6.1k, `LAW-GPT` 1.2k, `lawyer-llama` 1.0k) all bet on fine-tuning 6B–13B weights on static statute/bar-exam datasets. Within 12–18 months, frontier general models (Claude, GPT, DeepSeek, Qwen) crushed static legal fine-tunes on reasoning, while lab funding and PhD graduation cycles ended maintenance.
2. **Deliverable Mismatch (Chat Windows vs. Legal Artifacts)**: Academic demos output plain-text paragraphs in a Gradio web UI. Practicing lawyers do not bill for chat transcripts—they deliver **Word documents with Track Changes, court-ready evidence directories (证据目录), dated fact timelines, and annotated PDFs** where every single claim can be verified in 2 seconds before a judge or partner.
3. **The Deployment & Privilege Chasm**: Projects that *do* get the architecture right (like `OpenContracts` or a `RAGFlow + Dify + MinerU` stack) require Docker, Postgres, Redis, GPU/Ollama orchestration, and DevOps maintenance. Solo lawyers and boutique teams cannot deploy them, so they fall back to insecure consumer chat or horizontal desktop tools (`AnythingLLM`) that lack legal structure.
4. **Missing Longitudinal Memory**: Almost every open-source legal repo operates in one of two broken modes: either **stateless Q&A** (forgets the case immediately) or **flat document chunking** (treats a 500-page lawsuit as an unordered bag of text chunks). None maintain an evolving, structured, cross-document **legal memory** that tracks entities, dates, amendments, contradictions, and the lawyer's own reusable playbooks over time.

### How Lawyer Piggy Breaks Out
- **Build Memory & Verification, Never Compete on Base Weights**: Stay strictly model-agnostic (supporting local/private models and frontier APIs) and invest 100% of engineering depth into **persistent, verifiable legal memory**—the exact layer horizontal tools (`AnythingLLM`, `Open WebUI`, `RAGFlow`) will never specialize in and academic repos never build.
- **Zero-Friction Local-First Privacy by Default**: Match `AnythingLLM`'s desktop-level onboarding simplicity and `new-litigation-visualization`'s offline-script ethos, so a lawyer can drop a confidential dossier folder and get value in minutes without Docker/DevOps.
- **Deliver Native Legal Artifacts Anchored to Source Coordinates**: Every output (timeline, evidence directory, issue matrix, redline memo) must be exportable to lawyer-native formats (Word/Excel/Markdown/HTML dashboard) with **one-click PDF bounding-box jump-back**, turning Lawyer Piggy from an "AI chatbot" into a trusted second brain that grows smarter with every matter.

---

## Top 3 Architectural Lessons

1. **Enforce Citation Grounding & Refusal in Deterministic Code, Not Prompts (`OpenContracts` + `regulated-rag` + `groundmark`)**
   - Store layout-faithful spatial coordinates (`[page, x0, y0, x1, y1]`, character offsets, and SHA-256 file hashes) at ingestion time (leveraging engines like `MinerU` / `PyMuPDF` / `pypdfium2` / `Docling`).
   - Run a deterministic post-generation verification gate (exact/Smith-Waterman alignment + chunk-ID membership check): if a generated date, amount, or legal claim cannot resolve to a verified bounding box in the case corpus, **refuse or flag it in code** rather than trusting the LLM to self-police.

2. **Decouple "Matter Memory" from "Practitioner Memory" with Hard Confidentiality Boundaries (`AnythingLLM` + `OpenContracts`)**
   - Adopt strict per-matter cryptographic/workspace isolation so Client A's privileged facts can never leak into Client B's retrieval context.
   - Simultaneously build a clean, opt-in **de-identified Practitioner Memory layer** (clause playbooks, preferred drafting style, court/judge procedural patterns, reusable legal syllogisms) so the lawyer's personal expertise compounds across matters—solving the fatal silo limitation of flat RAG workspaces.

3. **Combine Deterministic Scripts/Schemas for Structured Legal Outputs with Frontier LLMs for Extraction (`docassemble` + `new-litigation-visualization`)**
   - Let LLMs do what they are great at (extracting structured entities, dates, obligations, and contradictions from messy scans/chat logs into a strict JSON schema), and let **deterministic local code** handle sorting, arithmetic/date validation, cross-exhibit contradiction checks, and rendering court-ready deliverables (timelines, evidence directories, Word redlines, interactive dashboards).

---

## References & Footnotes

[^1]: `Open-Source-Legal/OpenContracts` — GitHub repository (1,593 stars, 207 forks, MIT, last push 2026-12-27): https://github.com/Open-Source-Legal/OpenContracts
[^2]: `jhpyle/docassemble` — GitHub repository (1,028 stars, 330 forks, MIT, last push 2026-12-24) & docs: https://github.com/jhpyle/docassemble ; https://docassemble.org
[^3]: `PKU-YuanGroup/ChatLaw` — GitHub repository (7,658 stars, 620 forks, AGPL-3.0, last push 2025-01-04): https://github.com/PKU-YuanGroup/ChatLaw
[^4]: `pengxiao-song/LaWGPT` (6,051 stars, last push 2024-06-11), `LiuHC0428/LAW-GPT` (1,197 stars, last push 2024-05-13), `AndrewZhe/lawyer-llama` (1,005 stars, last push 2024-08-28): https://github.com/pengxiao-song/LaWGPT ; https://github.com/LiuHC0428/LAW-GPT ; https://github.com/AndrewZhe/lawyer-llama
[^5]: `FudanDISC/DISC-LawLLM` — GitHub repository (964 stars, 99 forks, Apache-2.0, last push 2025-05-27): https://github.com/FudanDISC/DISC-LawLLM
[^6]: `infiniflow/ragflow` — GitHub repository (95,959 stars, 11,752 forks, Apache-2.0, last push 2026-12-27): https://github.com/infiniflow/ragflow
[^7]: `Mintplex-Labs/anything-llm` (69,689 stars, MIT, last push 2026-12-24) & `open-webui/open-webui` (162,239 stars, last push 2026-12-25): https://github.com/Mintplex-Labs/anything-llm ; https://github.com/open-webui/open-webui
[^8]: `opendatalab/MinerU` — GitHub repository (86,991 stars, 7,098 forks, last push 2026-12-27): https://github.com/opendatalab/MinerU
[^9]: `MiaoQichuan/new-litigation-visualization` (把法律画出来) — GitHub repository (212 stars, 26 forks, AGPL-3.0, last push 2026-12-23): https://github.com/MiaoQichuan/new-litigation-visualization
[^10]: `RZ-Logic/regulated-rag` (MIT, last push 2026-05-09), `populationgenomics/groundmark` (MIT, last push 2026-05-21), `LucidPaths/evidence-bound-document-extraction` (AGPL-3.0, last push 2026-09-18): https://github.com/RZ-Logic/regulated-rag ; https://github.com/populationgenomics/groundmark ; https://github.com/LucidPaths/evidence-bound-document-extraction
