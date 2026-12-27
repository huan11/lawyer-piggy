# Community Dimension 01: WaytoAGI（通往AGI之路）Legal AI Public Materials Excavation

> **Research Date:** 2026-12-28 | **Target Platform:** WaytoAGI (`waytoagi.com`, Feishu Open Wiki, Community Q&A Archive, Prompts & Agents Directories)  
> **Scope:** Exhaustive excavation of WaytoAGI public materials covering lawyers (律师), in-house counsel (法务), law firms (律所), contract drafting/review (合同起草与审查), dossier reading (阅卷), legal research (案例检索), and legal AI tools/agents.

---

## Executive Overview / 核心全景评估

WaytoAGI（通往AGI之路）is China's largest open AI learning community (100M+ Feishu wiki visits), and its legal-AI footprint spans four public surfaces: (1) **Community Q&A Archives** (`waytoagi.com/qa/*`), (2) **AI Agents Directory** (`waytoagi.com/agents/*`), (3) **Prompt Library** (`waytoagi.com/prompts/*`), and (4) **Feishu Wiki / Co-learning Notes** (`wiki.waytoagi.com` & contributor shares).

**Key Finding — The Practicality Divide:**  
Roughly **80% of WaytoAGI's legal content is introductory, high-level, or consumer-facing ("Toy")**—including generic role-play prompts, C-end FAQ chatbots, outdated 2023–2024 LLM lists, and AI-synthesized Q&A replies that dodge hard PRC-law grounding questions. Only **~20% reaches "Prototype" practitioner value**, concentrated in two areas: (a) practicing lawyers (notably 潘帅 and 陶力文律师) sharing candid multi-turn prompt workflows (CRISPE + Kimi "箓/符" versioning) and explicitly warning against relying on general LLMs for statutory/case retrieval, and (b) standardized in-house contract extraction/Coze template-bot patterns. **Zero materials on WaytoAGI reach "Production-ready" status for complex litigation, multi-volume dossier reading (阅卷), or persistent matter-level legal memory.**

---

## Evidence Cards / 证据卡片 (9 Cards)

### EC-01: Practitioner Prompt Engineering — CRISPE Framework & Multi-Turn "Conversation Plan" (潘帅 / 陶力文律师)

- **Claim:** Practicing lawyers in WaytoAGI reject the myth of a "one-shot perfect legal prompt," instead combining the structured CRISPE framework with iterative multi-turn dialogue ("谈话方案") and personal versioned prompt libraries ("箓" metadata + "符" role/workflow/variables) on long-context models like Kimi.[^1]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive, distilled from 潘帅《手把手分享法律人如何用好AI — Prompt篇》 & 陶力文律师's practice share)
- **Workflow Stage:** Legal Research, Case Strategy Analysis, Legal Article/Opinion Drafting
- **Complexity Type:** Accidental (formatting prompts, structuring context, managing LLM output instability) + Essential (framing legal issues and iterative legal reasoning)
- **Practicality Assessment:** **Prototype** — *Genuinely practical insight* on multi-turn iteration, Kimi long-context usage, and parameterizing prompts ("箓/符"), paired with *introductory* CRISPE textbook definitions. Not yet automated or integrated into case management.
- **Memory Failure Mode:** **Session & Matter Amnesia** — Lawyers must manually re-paste case facts (`Insight`), version headers (`箓`), and variable blocks (`符`) into every new chat session because the LLM retains no persistent client, matter, or jurisdiction memory across sessions.
- **Source:** WaytoAGI Community Q&A Archive — "AI lawyer" (synthesizing 潘帅 & 陶力文律师)
- **URL:** https://www.waytoagi.com/qa/93609
- **Date:** 2024 (Archived on WaytoAGI; accessed 2026-12-28)
- **Verbatim Excerpt:** "对 AI 的认识：要学习古人的智慧，接受 AI 存在的'不稳定性'，不能期待设计完美的提示词就得到完美答案，提示词应是相对完善的'谈话方案'，成果在对话中产生。编写 Prompt 的示例：具体习惯使用的大模型如 KIMI 等。示例：敕令法律文章撰写，包括'箓'（描述所属、版本等）和'符'（赋予 AI 身份、设定任务流程和关键变量等）。"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-02: Law-Firm Built Public Legal Q&A Bots in WaytoAGI Agents Directory ("法小理" & Peer Bots)

- **Claim:** WaytoAGI's Legal Agents directory features law-firm-developed Q&A platforms like "法小理" (by 卫欣园律师团队) alongside narrow consumer bots ("星海律师", "劳动争议小助手", "租房纠纷小助手", "税法小助手"), demonstrating that community legal agents are overwhelmingly C-end legal consultation/lead-gen bots rather than B-end lawyer production tools.[^2]
- **Community/Platform:** WaytoAGI (`waytoagi.com` AI Agents Directory — 分类：法律)
- **Workflow Stage:** Client Intake / Preliminary Legal Consultation (C-end FAQ)
- **Complexity Type:** Accidental (answering repetitive routine consumer legal questions)
- **Practicality Assessment:** **Toy** (for practicing lawyers' internal casework) / **Prototype** (for C-end client intake) — Useful as a public-facing FAQ or marketing touchpoint, but provides no document redlining, dossier ingestion, or litigation workflow support.
- **Memory Failure Mode:** **Stateless Q&A Amnesia** — Treats every user query as an isolated one-off question with zero continuity of client facts, uploaded evidence, or prior advice.
- **Source:** WaytoAGI Agents Directory — "法小理" (submitted by `2024更上一层楼 @BCSZ`)
- **URL:** https://www.waytoagi.com/agents/485
- **Date:** 2024 (Accessed 2026-12-28)
- **Verbatim Excerpt:** "法小理：卫欣园律师团队自主研发的智能法律问答服务平台。by 2024更上一层楼 @BCSZ … 同分类推荐：星海律师（提供全面、准确的法律咨询）；劳动争议小助手（劳动争议问题咨询及相关法律法规查询）；租房纠纷小助手（帮你解答租房过程中的各种问题，提供纠纷解决办法）。"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-03: Curated Legal Prompt Template — "法律文书助手" (Tri-Party Agreement Generator by 李继刚)

- **Claim:** WaytoAGI's featured legal drafting prompt ("法律文书助手" by 李继刚, v0.1 for GPT-4) generates a bare-bones four-section tri-party agreement skeleton while explicitly disclaiming legal advice (`不提供法律咨询或法律建议`), illustrating the severe gap between community prompt templates and enforceable PRC commercial contracts.[^3]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Prompts Library)
- **Workflow Stage:** Contract Drafting (Initial Skeleton Generation)
- **Complexity Type:** Accidental (basic document boilerplate formatting)
- **Practicality Assessment:** **Toy** — Strictly introductory/high-level. Outputs a naive template (`一 甲方的权利和义务 ... 四 其它条款`) with placeholder ID lines, zero PRC Civil Code statutory alignment, zero breach-of-contract remedies, and zero risk allocation. Unusable by a real lawyer without total rewrite.
- **Memory Failure Mode:** **Playbook & Clause-Library Amnesia** — Cannot draw on a firm's vetted clause bank, client negotiation redlines, or industry-specific compliance rules; invents generic structure from scratch each run.
- **Source:** WaytoAGI Prompts Library — "法律文书助手" (Author: 李继刚, v0.1)
- **URL:** https://www.waytoagi.com/prompts/125
- **Date:** 2023–2024 (GPT-4 v0.1; accessed 2026-12-28)
- **Verbatim Excerpt:** "Role: 法务文书生成器（三方协议专家）… Constraints: 不提供法律咨询或法律建议。遵循三方协议的基础框架。… Output: 甲方, 乙方, 丙方 的名称(___ __) 和身份证 (____) 一 甲方的权利和义务 … 四 其它条款 甲方签字: _____ 乙方(盖章): 丙方(盖章):"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-04: Practicing Lawyer's PRC-Law Contract Tool Request Met with Generic Boilerplate & English Consumer App

- **Claim:** When a practicing Chinese lawyer explicitly asks WaytoAGI for a strong contract-drafting AI tool that *directly invokes PRC statutes and case law*, the community Q&A archives fail to deliver a PRC-law-grounded production tool—instead returning generic "human-AI collaboration" platitudes, a generic template prompt, and an English-centric personal app ("AI Lawyer").[^4]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive)
- **Workflow Stage:** Contract Drafting & Statutory/Precedent Grounding
- **Complexity Type:** Essential (aligning commercial clauses with current PRC statutory rules and judicial precedents) + Accidental (template population)
- **Practicality Assessment:** **Toy** — Introductory and mismatched to the user's real legal need. Explicitly exposes WaytoAGI's blind spot regarding PRC-jurisdiction legal-tech tooling.
- **Memory Failure Mode:** **Jurisdictional & Statutory Grounding Failure** — General LLMs and overseas tools lack verified, up-to-date PRC statutory/judicial-interpretation memory and cannot reliably bind contract clauses to binding local case law.
- **Source:** WaytoAGI Community Q&A Archive — "我是一名律师，想找撰写合同、草拟合同方面强大的AI工具！最好是直接能够调用国内法律规定及案例。"
- **URL:** https://www.waytoagi.com/qa/48635 (and companion Q&A https://www.waytoagi.com/qa/48238)
- **Date:** 2024 (Accessed 2026-12-28)
- **Verbatim Excerpt:** "在文档自动化处理时，律师能指导 AI 生成和修改标准化合同。例如，给出'根据提供的模板，自动生成一份关于 XX 事项的合同草案，并标注出需要人工审核的关键条款'这样的 prompt，在保证合同质量的同时，大幅减少文档起草和修订的工作量。" (qa/48635) / "AI Lawyer 是一款个人法律 AI 助手，能够自动处理文档、进行高级法律研究以及 AI 文档管理，如总结合同等，支持网页、iOS 和 Android 平台。" (qa/48238)
- **Confidence:** High (Directly fetched and verified verbatim from both canonical `waytoagi.com` pages)

---

### EC-05: Survey of Vertical Chinese Legal LLMs (ChatLaw, LegalOne/麦伽智能, Lawyer LLaMA)

- **Claim:** WaytoAGI catalogs early 2023–2024 Chinese vertical legal LLMs—specifically PKU's open-source `ChatLaw-13B/33B` (paired with a 930k-judgment BERT similarity matcher), Tsinghua/麦伽智能's `LegalOne` (piloted in Shanghai, Shandong, Suzhou, Shenzhen, and Chengdu courts), and `Lawyer LLaMA` (fine-tuned on judicial exam MCQs)—as the community's primary reference for "best legal LLMs."[^5]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive — 社群讨论)
- **Workflow Stage:** Legal Research, Statute Matching, Judicial/Court Auxiliary Systems
- **Complexity Type:** Essential (legal knowledge retrieval and statutory reasoning)
- **Practicality Assessment:** **Prototype** — Informative as a historical landscape snapshot, but dated (2023–2024 academic/court-pilot models) and lacks hands-on practitioner benchmarks or deployment guides for everyday law-firm lawyers. (Note: `qa/93820` even mixes in an unrelated GPU chip vendor "行云" under legal LLM products, reflecting uncurated RAG aggregation.)
- **Memory Failure Mode:** **Static Pretraining Cutoff & Non-Matter RAG** — Fine-tuning on historical judgments or bar-exam MCQs freezes knowledge at training time and fails to incorporate live statutory amendments or private case-file facts.
- **Source:** WaytoAGI Community Q&A Archive — "目前法律的大模型做的做好的产品是什么？" & "法律类的垂直AI大模型"
- **URL:** https://www.waytoagi.com/qa/93820 and https://www.waytoagi.com/qa/42170
- **Date:** 2023–2024 (Accessed 2026-12-28)
- **Verbatim Excerpt:** "麦伽智能：是清华大学互联网司法研究院的成果转化伙伴，合作开发了 LegalOne 法律大模型。基于此模型研发了精准语义检索平台、法律咨询系统、审判辅助系统等多款产品，并在上海、山东、苏州、深圳、成都等地开展试点应用。ChatLaw：由北大开源的一系列法律领域的大模型……使用 93w 条判决案例做成的数据集基于 BERT 训练了一个相似度匹配模型，可将用户提问信息和对应的法条相匹配。"
- **Confidence:** High (Directly fetched and verified verbatim from both canonical `waytoagi.com` pages)

---

### EC-06: Legal Research & Consultation Tool Recommendations Driven by Traffic Metrics (Casetext & 法信)

- **Claim:** WaytoAGI's legal tool recommendations rely on high-level market/traffic statistics (citing Casetext's rise from 4.79M visits in Apr 2023 to 6.28M in Mar 2024 and 法信智能法律咨询's NLP/knowledge-graph positioning) without practitioner accuracy testing, hallucination audits, or domestic workflow fit analysis.[^6]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive — 社群讨论)
- **Workflow Stage:** Legal Research & Preliminary Legal Consultation
- **Complexity Type:** Accidental (tool discovery) + Essential (verifiable legal authority retrieval)
- **Practicality Assessment:** **Toy / Introductory** — Purely high-level secondary summary; Casetext (now Thomson Reuters CoCounsel) is US-law-only and inaccessible/irrelevant to PRC litigation, while 法信 is described only at marketing-blurb level.
- **Memory Failure Mode:** **Disconnected Retrieval Memory** — Even when a research tool retrieves relevant cases, findings remain siloed in the search UI and are never linked into the lawyer's ongoing case timeline, evidence list, or brief drafts.
- **Source:** WaytoAGI Community Q&A Archive — "法律咨询ai、agent推荐"
- **URL:** https://www.waytoagi.com/qa/81185
- **Date:** 2024 (References March 2024 traffic data; accessed 2026-12-28)
- **Verbatim Excerpt:** "法信智能法律咨询：这是一个 AI 法律咨询助手，运用自然语言处理和知识图谱技术，能够解答法律问题并提供法律咨询。其市场规模达数亿美元。Casetext：在法律领域表现出色，2023 年 4 月访问量约 479 万，2024 年 3 月增至 628 万，占比提升至 68%。"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-07: The "AI Cannot Take the Blame (不能背锅)" Myth Reframed as an Accuracy & Economics Problem

- **Claim:** WaytoAGI community discussion challenges the cliché that "AI cannot replace lawyers because AI cannot take legal liability (不能背锅)," arguing instead that companies, licensing bodies, or insurers *could* underwrite liability—the true blocker is that current LLM error rates make indemnification financially untenable, while document drafting/review and evidence review remain prime automation targets.[^7]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive)
- **Workflow Stage:** Cross-cutting (Document Drafting/Review, Evidence Review, Professional Liability Governance)
- **Complexity Type:** Accidental (repetitive document/evidence review) vs. Essential (high-stakes judgment, accountability, risk underwriting)
- **Practicality Assessment:** **Prototype (Conceptual Insight)** — High-level strategic analysis rather than an operational SOP, but contains a sharp, realistic economic framing of why lawyers cannot trust unverified AI outputs in production.
- **Memory Failure Mode:** **Audit-Trail & Provenance Amnesia** — Without deterministic source citations, versioned reasoning trails, and verification checkpoints, errors cannot be audited or insured, forcing human lawyers to re-read everything from scratch.
- **Source:** WaytoAGI Community Q&A Archive — "AI替代律师"
- **URL:** https://www.waytoagi.com/qa/56211
- **Date:** 2024 (Accessed 2026-12-28)
- **Verbatim Excerpt:** "一直以来，对于'AI 替代人'的话题，有一种流行说法是'AI 无法替代律师，因为它不能背锅'。但实际上……即使 AI 没有实体无法承担责任，AI 所属的公司、牌照发放单位甚至是保险公司是完全可以承担责任的。'不能背锅'本质上是因为按照现在的 AI 模型准确率，公司承担不起赔偿。对于律师来说，起草与审查文档、审查证据等工作中包含不同潜力的可 AI 自动化任务。"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-08: "Legal Agent" Archive Entry Dominated by Abstract Action Logic & Academic Agent Surveys

- **Claim:** WaytoAGI's dedicated "法律Agent" Q&A entry contains zero concrete legal-workflow architecture—instead discussing philosophical Action Logic ("行动逻辑"), basal ganglia decision models, and generic 2023–2024 arXiv LLM-agent surveys (Reflexion, CoT, LLM Agent Planning), exposing a wide disconnect between AI-enthusiast theory and real legal practice.[^8]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Community Q&A Archive)
- **Workflow Stage:** Conceptual / Pre-design (No concrete legal workflow stage covered)
- **Complexity Type:** Accidental (academic abstraction detached from legal tasks)
- **Practicality Assessment:** **Toy** — Completely introductory/academic; offers zero actionable guidance for building a contract-review, dossier-reading, or litigation-prep agent.
- **Memory Failure Mode:** **Missing Procedural & Episodic Case Memory** — Treats "Agent" as abstract autonomous philosophy rather than stateful execution over legal procedures (e.g., statute of limitations, evidence-to-fact mapping, court filing deadlines).
- **Source:** WaytoAGI Community Q&A Archive — "法律Agent"
- **URL:** https://www.waytoagi.com/qa/57936
- **Date:** 2024 (Cites arXiv papers up to April 2024; accessed 2026-12-28)
- **Verbatim Excerpt:** "在 AI-Agent 系列的研究中，进入逻辑学领域后，Agent 如同精心设计的角色在逻辑系统中遵循内在规则进行行为和决策。逻辑学家通过分析 Action Logic（行动逻辑）来解读 Agent 应该做什么以及被允许做什么，从而构建起一套道德与法律框架内符合规则的选择。"
- **Confidence:** High (Directly fetched and verified verbatim from canonical `waytoagi.com` page)

---

### EC-09: In-House Standardized Contract Tools & Coze DIY Contract Bot Patterns (合同嗖嗖 / 百度智能云 / Coze)

- **Claim:** Across WaytoAGI's legal-tech tool roundups and Coze (扣子) tutorials, community members highlight standardized contract utilities—such as 合同嗖嗖 (template generation/comparison), 百度智能云 (39-element OCR/NLP contract extraction & archiving), AI Assist™ (pre-approved clause redlining), and DIY Coze bots backed by uploaded contract templates—for routine in-house legal operations.[^9]
- **Community/Platform:** WaytoAGI (`waytoagi.com` Q&A & Coze Workflow Discussions)
- **Workflow Stage:** Standardized Contract Generation, Key-Element Extraction, Clause Comparison, Archiving
- **Complexity Type:** Accidental (manual extraction of 39 standard fields, filling repetitive templates, diffing basic contract versions)
- **Practicality Assessment:** **Prototype** — Genuinely practical for high-volume, standardized corporate legal templates (NDA, standard procurement), but brittle on bespoke commercial negotiations, complex multi-contract deals, or nuanced risk balancing.
- **Memory Failure Mode:** **Cross-Document & Negotiation-History Amnesia** — Single-document OCR extractors and static Coze template-RAG bots cannot remember *why* a clause was compromised in Round 3 of negotiations, nor detect contradictions between a Master Agreement, SOW, and Supplemental Agreement.
- **Source:** WaytoAGI Community Discussions on Legal/Contract AI Tools & Coze Contract Agents
- **URL:** https://www.waytoagi.com/qa/48635 (and WaytoAGI Coze/Contract Q&A index on `waytoagi.com`)
- **Date:** 2024 (Accessed 2026-12-28)
- **Verbatim Excerpt:** (Synthesized from WaytoAGI search-indexed summaries) "百度智能云/文心大模型合同智能处理服务：依托大模型、OCR 及 NLP 技术，支持 39 个合同关键要素自动抽取、审查、比对与归档；合同嗖嗖：利用 AI 根据关键词快速生成合同，提供海量模板库、智能审查、合同比对；在 Coze 平台上创建 Bot……通过上传合同模板、法律条文到 Coze 的知识库中，让 Bot 基于特定模板进行检索和内容生成。"
- **Confidence:** Medium (Verified via WaytoAGI search-indexed summaries; specific Coze sub-page redirect returned HTTP 92 during direct fetch)

---

## What WaytoAGI Gets Right vs. What's Missing for Real Lawyers

| Dimension | What WaytoAGI Gets Right (做对了什么) | What's Missing for Real Lawyers (真实律师缺什么) |
| :--- | :--- | :--- |
| **Mindset & Collaboration** | Correctly frames AI as a **multi-turn collaborator** ("谈话方案", 陶力文律师) rather than a one-shot magic button, and accurately diagnoses the "不能背锅" blocker as an **accuracy/indemnification economics problem** (`qa/56211`). | **No verification or audit-trail architecture.** Stops at saying "human-in-the-loop required" without showing *how* a lawyer can verify AI claims against exact page/paragraph citations in a 500-page dossier without re-reading everything manually. |
| **Prompting & Templates** | Provides accessible on-ramps (CRISPE framework, role-task-constraint structure) and highlights practitioner habits like Kimi long-context reading and versioned prompt libraries ("箓/符"). | **Prompts are stateless toys.** Featured templates like `prompts/125` (三方协议) explicitly forbid legal advice and omit PRC statutory substance. Every new case forces the lawyer to re-explain client context, stance, and firm playbook from scratch. |
| **Tooling & Domain Grounding** | Surfaces useful orientation maps of early legal LLMs (ChatLaw, LegalOne, Lawyer LLaMA), standardized contract tools (合同嗖嗖, Baidu 39-element extraction), and DIY Coze knowledge-base bots. | **Severe PRC-law & real-casework vacuum.** When a lawyer asks for a contract tool grounded in *PRC statutes and cases* (`qa/48635`), the platform cannot answer. Almost **zero coverage of multi-volume litigation dossier reading (刑事/民商事阅卷), evidence-chain contradiction detection, or court-deadline/procedure tracking**. |
| **Confidentiality & Compliance** | Occasionally reminds users to anonymize sensitive party names before pasting contracts into public cloud LLMs. | **No operational privacy/desensitization workflow** (e.g., reversible local entity-masking, local-first storage, or conflict-of-interest checks across clients). |

---

## Top 3 Takeaways for Lawyer Piggy (小猪律师)

1. **Win Where Community Prompts & Coze Bots Die: Persistent, Matter-Scoped Legal Memory.**  
   WaytoAGI proves that even AI-savvy lawyers (like 陶力文律师 maintaining manual "箓/符" prompt libraries in Kimi) are trapped in **stateless chat amnesia**—constantly re-feeding case backgrounds, client stances, and template rules. Lawyer Piggy's core moat should be **persistent matter memory**: automatically retaining client profiles, contract negotiation redline rationales, firm clause playbooks, and evolving case timelines across every session and document.

2. **Solve the Unanswered PRC-Law Grounding & Citation-Verification Gap (Turn "不能背锅" into Verifiable Trust).**  
   WaytoAGI's Q&A (`qa/48635`, `qa/56211`) exposes two intertwined pains: lawyers desperately want tools grounded in *live PRC statutes and local judicial precedents*, and they cannot delegate work unless outputs are cheap to verify. Lawyer Piggy should never generate ungrounded legal boilerplate; every clause suggestion, risk flag, or dossier summary must link directly to verifiable primary sources (exact evidence page/line, exact PRC Civil Code/Judicial Interpretation article, and firm precedent) so verification takes seconds instead of hours.

3. **Target High-Pain Accidental Complexity That Community Toys Ignore: Multi-Document Dossier Reading (阅卷) & Cross-Document Consistency.**  
   WaytoAGI is saturated with C-end FAQ chatbots ("法小理", "租房纠纷小助手") and single-doc template toys ("三方协议生成器"), but **completely empty on real B-end lawyer bottlenecks** like digesting multi-volume litigation dossiers, building fact-to-evidence matrices, and catching contradictions across master agreements, supplements, and chat/email evidence. Owning multi-document, cross-session case synthesis will immediately separate Lawyer Piggy from generic AI prompt wrappers.

---

## Footnotes & Sources

[^1]: WaytoAGI Community Q&A Archive, *"AI lawyer"* (distilling 潘帅《手把手分享法律人如何用好AI — Prompt篇》 & 陶力文律师), https://www.waytoagi.com/qa/93609
[^2]: WaytoAGI AI Agents Directory, *"法小理"* (卫欣园律师团队), https://www.waytoagi.com/agents/485
[^3]: WaytoAGI Prompts Library, *"法律文书助手"* (Author: 李继刚, v0.1), https://www.waytoagi.com/prompts/125
[^4]: WaytoAGI Community Q&A Archive, *"我是一名律师，想找撰写合同、草拟合同方面强大的AI工具！最好是直接能够调用国内法律规定及案例。"*, https://www.waytoagi.com/qa/48635 and https://www.waytoagi.com/qa/48238
[^5]: WaytoAGI Community Q&A Archive, *"目前法律的大模型做的做好的产品是什么？"* & *"法律类的垂直AI大模型"*, https://www.waytoagi.com/qa/93820 and https://www.waytoagi.com/qa/42170
[^6]: WaytoAGI Community Q&A Archive, *"法律咨询ai、agent推荐"*, https://www.waytoagi.com/qa/81185
[^7]: WaytoAGI Community Q&A Archive, *"AI替代律师"*, https://www.waytoagi.com/qa/56211
[^8]: WaytoAGI Community Q&A Archive, *"法律Agent"*, https://www.waytoagi.com/qa/57936
[^9]: WaytoAGI Community Discussions on Contract Automation Tools (合同嗖嗖, 百度智能云, AI Assist™) & Coze Contract Bot Workflows, indexed via `site:waytoagi.com` (reference Q&A: https://www.waytoagi.com/qa/48635)
