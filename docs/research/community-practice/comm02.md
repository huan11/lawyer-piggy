# Community Dimension 02: Coze, Dify, n8n & Feishu/WeCom Legal AI Workflows
# 社区实践维度 02：扣子（Coze）、Dify、n8n 与飞书/企微法律 AI 工作流拆解

- **Research Date / 调研日期**: 2026-12-28
- **Focus / 核心议题**: Real legal AI workflows shared across WaytoAGI, Juejin (掘金), CSDN, Zhihu (知乎), GitHub, DEV Community, and Reddit (`r/n8n`) — covering Coze (扣子) ChatFlows, Dify RAG/Workflow pipelines, n8n private automation, and Feishu Bitable / WeCom (企业微信) legal ops bots.
- **Core Thesis / 核心结论**: Low-code workflow builders (Coze, Dify, n8n, Feishu Bitable) lowered the barrier for lawyers and builders to assemble a legal AI demo in 10 minutes, but exposed a stark **survival split**. Workflows that handle **deterministic operational glue**—client intake routing, Feishu Bitable case ledgers, court deadline alerts, and Clio/CRM syncing with Human-in-the-Loop (HITL) gates—**survive in production**. By contrast, visual canvas workflows attempting **deep substantive legal reasoning** (long-contract review, cross-clause risk auditing, full litigation drafting) routinely stall as **Toys or Prototypes** due to OCR/layout collapse, fixed-token chunking severing cross-references, JSON/branching fragility, lack of native Word redline writeback, and the absence of persistent, auditable matter memory.

---

## Evidence Cards / 证据卡片

### EC-01: Coze Contract Review Tutorials Optimize for 1-Page Synthetic Demos, Not Real Agreements
- **Claim**: Popular Chinese builder tutorials for Coze (扣子) contract review ChatFlows rely on a linear 3-node pattern (`Start → LLM → End`) tested against 1-page synthetic contracts with obvious blank underscores and textbook-illegal clauses (e.g., *"最终解释权归乙方所有"*), omitting OCR, clause-level playbooks, and Word track-changes writeback.[^1]
- **Community/Platform**: Juejin (掘金)
- **Workflow Stage**: Contract Review (Initial Screening)
- **Complexity Type**: Accidental (manual prompt/report copy-paste) masquerading as Essential (substantive commercial risk negotiation)
- **Practicality Assessment**: Toy
- **Memory Failure Mode**: Stateless Session (no client stance, deal history, or playbook memory)
- **Source**: 花生工具箱 — *【Coze工作流教程】合同自动审查工作流AI智能体 | 扣子(Coze)搭建【合同/文档审查】工作流实战案例分享*
- **URL**: https://juejin.cn/post/7513541464951308338
- **Date**: 2025-06-09
- **Verbatim Excerpt**: "以《采购大豆油合同》为例，职场常见的合同审查工作流搭建……条款完整性问题：合同中产品规格、数量、单价、总价、交货期限……均未填写……合同第九条中‘本合同的最终解释权归乙方所有’，该条款不符合《民法典》规定，属于无效条款，应删除。"
- **Confidence**: High

### EC-02: Solo Lawyer Builds Coze Judgment Summarizer to Cure Multi-Turn LLM Memory Drift
- **Claim**: A Tsinghua-educated investment/transaction lawyer spent two days building a Coze judgment-summarization workflow (`裁判文书总结小助手`) specifically because raw multi-turn chats with LLMs (e.g., Kimi) suffered from context drift and forgot instructions after several rounds, yet immediately hit file-upload-to-LLM parameter wiring pitfalls in Coze's visual canvas.[^2]
- **Community/Platform**: Juejin (掘金) & Xiaohongshu (小红书)
- **Workflow Stage**: Case Law Research & Batch Judgment Summarization
- **Complexity Type**: Accidental (repetitive prompt re-entry & file parsing glue)
- **Practicality Assessment**: Prototype
- **Memory Failure Mode**: Context Drift (multi-turn instruction forgetting across batch case files)
- **Source**: 水木臻 (Investment & Transaction Lawyer) — *纯法律人从0学AI记录(1)-用coze做了个裁判文书总结助手*
- **URL**: https://juejin.cn/post/7453757091138224140
- **Date**: 2024-12-29
- **Verbatim Excerpt**: "因为我写文章有批量搜索和查阅相关裁判文书的需求，问大模型的话每次得输入很长的prompt，而且受限于大模型的记忆能力，问几轮后，大模型有时就会忘了自己要干啥了，那为什么不研究一下工作流呢？……刚开始天真地以为，用户上传文件的参数直接给到大模型，然后输出大模型的结果就ok。"
- **Confidence**: High

### EC-03: Coze + Python Civil Complaint Generator Splits Drafting into 5 Court-Filing Nodes to Prevent Collapse
- **Claim**: Builders attempting commercializable civil complaint (民事起诉状) generation in Coze + Python discovered that adapting a lawyer-letter prompt fails immediately under court scrutiny; survival requires decomposing drafting into 5 strict nodes—fact JSON extraction, filing-eligibility gate (`要件校验`), cause-of-action/statute mapping, locked text template, and final court draft—while intentionally isolating downstream nodes from noisy raw user narratives.[^3]
- **Community/Platform**: CSDN (cross-posted to WeChat, Zhihu, Juejin)
- **Workflow Stage**: Litigation Drafting (Civil Complaint / 起诉状)
- **Complexity Type**: Essential (cause-of-action & statutory element verification) constrained by Accidental (court formatting & input sanitization)
- **Practicality Assessment**: Prototype
- **Memory Failure Mode**: Noise Contamination / Context Overload (raw user text corrupting downstream legal reasoning if not stripped into structured JSON)
- **Source**: 盼哥PyAI实验室 — *我用 Coze+python 把「律师函」升级成「民事起诉状」：一套能直接接单的 AI 工作流拆解（完整实战）*
- **URL**: https://blog.csdn.net/qq_21106275/article/details/156514045
- **Date**: 2026-09-05
- **Verbatim Excerpt**: "律师函解决的是‘吓不吓得住对方’，起诉状解决的是‘法院收不收、判不判’……容错空间极低……把‘法律写作’，拆成‘法院能执行的流程节点’：① 需求分析（事实结构化 JSON）→ ② 要件校验（模拟法院立案审查）→ ③ 案由&法律识别（只接要件校验的输出，不再回看用户原始描述；越靠近裁判结果的节点，输入必须越干净）→ ④ 文本模板（结构稳定器）→ ⑤ 起诉状生成。"
- **Confidence**: High

### EC-04: Production-Leaning Dify Contract Review Requires Wrapping Dify in a Custom Flask HITL Backend
- **Claim**: To turn a Dify contract review workflow into a usable internal tool for 7 common contract types (procurement, NDA, employment, service), developers had to build a dedicated Flask web wrapper featuring dynamic form generation (`GET /parameters`), custom SSE stream parsing for `workflow_paused` / `workflow_finished` Human-in-the-Loop approval states, and `python-docx`/`reportlab` report exporters—confirming that Dify's native UI alone cannot close real legal approval loops.[^4]
- **Community/Platform**: GitHub
- **Workflow Stage**: Contract Review, Risk Escalation & Approval Reporting
- **Complexity Type**: Accidental (approval state handoff, file upload plumbing, Word/PDF export formatting)
- **Practicality Assessment**: Prototype
- **Memory Failure Mode**: Disconnected Artifact Trail (exports standalone summary reports rather than anchoring redlines/comments inside the live Word contract)
- **Source**: `hdhsh125/contract-review-assistant` — *基于 Flask + Dify Workflow API 的智能合同审查平台*
- **URL**: https://github.com/hdhsh125/contract-review-assistant
- **Date**: 2026-06-28
- **Verbatim Excerpt**: "基于 Flask + Dify Workflow API 构建的智能合同审查平台，实现「合同上传 → AI 自动审查 → 人工审批确认 → Word/PDF 报告导出」的一站式闭环，将单份合同审查时间从 30 分钟压缩至 3 分钟……自研 SSE 协议解析器，从 Dify 事件流中提取 `workflow_paused` / `workflow_finished` 等关键节点；完整实现工作流暂停 → 提交人工审批表单 → 拉取恢复事件流的多轮审批链路。"
- **Confidence**: High

### EC-05: 424-Repo Chinese Legal AI Audit Reveals Practitioner Migration from Cloud ChatFlows to Local Skills & Native Word OOXML
- **Claim**: A curated audit of 424 open-source Chinese legal AI repositories (292 reviewed) shows practicing lawyers shifting away from cloud Coze/Dify demo bots toward local-first modular toolkits—combining `MinerU` for dossier OCR, local DOCX redactors (`legal-doc-redactor`), and Word-native OOXML comment/revision skills (`contract-copilot.skill`, `openlawkit`)—while explicitly warning that passing software tests never guarantees legal accuracy.[^5]
- **Community/Platform**: GitHub (Chinese LegalTech & Lawyer-Builder Community)
- **Workflow Stage**: Full Legal Stack (Contract Redlining, Dossier OCR, Local Redaction, Statute Lookup)
- **Complexity Type**: Accidental (privacy leakage, Word formatting destruction, unsearchable scanned dossiers)
- **Practicality Assessment**: Production-ready
- **Memory Failure Mode**: Verification Gap & Privacy Boundary Failure
- **Source**: `lilialla/awesome-legal-ai-zh` — *法律 AI 选型指南 (204 Stars, 424 Repos Indexed)*
- **URL**: https://github.com/lilialla/awesome-legal-ai-zh
- **Date**: 2026-12-18
- **Verbatim Excerpt**: "测试通过只说明指定工程测试在记录环境中运行成功，不证明法条、金额或法律结论正确……通用合同审查推荐 `cat-xierluo/contract-copilot.skill`（直接交付 Word 批注/修订，6 项 DOCX 回归测试通过）与 `qwertyzhu/openlawkit`（适合只添加 Word 原生批注、不修改合同正文，并要求 OOXML 完整性校验的场景）；案卷 OCR 与 PDF 解析推荐 `opendatalab/MinerU`；本地法律材料脱敏推荐 `moyupeng0422/legal-doc-redactor`。"
- **Confidence**: High

### EC-06: Feishu Bitable + Knowledge Q&A Survive in Law Firms Because Data Already Lives There
- **Claim**: Unlike standalone AI legal bots that suffer rapid abandonment, Feishu Bitable (多维表格) + AI field shortcuts + Knowledge Q&A succeed in knowledge-intensive teams and law firms because case metadata, chat threads, and meeting minutes (`飞书妙记`) already accumulate inside the workspace—enabling durable production automation for case intake, party/amount extraction, and statutory deadline alerts (举证期/开庭提醒).[^6]
- **Community/Platform**: Juejin (掘金) & Feishu / Aliyun Legal Ops Ecosystem
- **Workflow Stage**: Case Intake, Matter Ledger Management & Deadline Tracking
- **Complexity Type**: Accidental (fragmented client messages, manual case logging, missed procedural deadlines)
- **Practicality Assessment**: Production-ready
- **Memory Failure Mode**: Fragmented Context (solved partially when chats, minutes, and Bitable records stay inside one unified Feishu tenant)
- **Source**: 贾克斯的平行世界 (Feishu AI Early Integration Partner) — *拆解飞书AI：知识管理不可替代，多维表格意外突围*
- **URL**: https://juejin.cn/post/7525287931138342975
- **Date**: 2025-07-10
- **Verbatim Excerpt**: "当你用自然语言提问时，系统自动检索你有权限访问的飞书知识库文档。同时，它也会搜索你的聊天记录、会议纪要等相关上下文……你可以说它是 RAG 技术的应用。但关键在于，这事只有飞书能做深做好——因为你的核心企业数据本身就沉淀在飞书平台上……飞书多维表格定位已超越传统表格，向‘在线数据库+轻量级应用平台’演进。"
- **Confidence**: High

### EC-07: n8n Legal Intake Pipelines Reach Production on Clio API—At the Cost of Brittle Custom Code Glue
- **Claim**: Law firms running n8n in production achieve real ROI on "speed-to-lead" intake pipelines (`Webhook/WhatsApp/JotForm → PDF/OCR Extraction → LLM Triage → Clio API Matter Creation → HITL Retainer Approval`), but builders report significant maintenance friction mapping rigid Practice Management System (PMS) schemas (e.g., Clio's `calendar_owner` IDs and custom fields) via bespoke JavaScript/Python Code nodes.[^7]
- **Community/Platform**: Reddit (`r/n8n`) & Aliyun Developer Community (for WeCom/Feishu private n8n bridges)
- **Workflow Stage**: Client Intake, Conflict Check & Practice Management Sync
- **Complexity Type**: Accidental (manual intake data entry, cross-platform CRM/WeChat-to-Feishu synchronization)
- **Practicality Assessment**: Production-ready
- **Memory Failure Mode**: Schema Fragmentation / Cross-Tool Silo Drift
- **Source**: `r/n8n` Legal Automation Builders (*Built a full legal intake pipeline in n8n | PDF extraction → Clio API → retainer generation*) & Aliyun n8n WeChat/DingTalk/DB Bridge Guide
- **URL**: https://www.reddit.com/r/n8n/comments/1rlbcvw/built_a_full_legal_intake_pipeline_in_n8n_pdf/ | https://developer.aliyun.com/article/1685103
- **Date**: 2025-10 to 2026
- **Verbatim Excerpt**: "Built a full legal intake pipeline in n8n | PDF extraction → Clio API → retainer generation... integrating Clio via n8n's HTTP Request nodes involves specific hurdles—such as properly mapping Clio's `calendar_owner` requirements to actual Calendar IDs, querying existing matters, updating custom fields dynamically, and triggering automated retainer generation with lawyer sign-off before client-facing actions."
- **Confidence**: Medium

### EC-08: Large Contract PDFs (100+ Pages) Break Naive n8n/Dify RAG Chunking and Table OCR
- **Claim**: Across `r/n8n` and Dify Legal Ops threads, automating review of 100+ page procurement/government agreements against internal checklists fails under default PDF extractors and fixed-token chunking (e.g., 500 tokens): pricing/liability tables lose column alignment, and cross-referenced clauses (such as a Force Majeure clause citing a notice period 10 pages earlier) are severed across vector chunks—forcing complex self-hosted PaddleOCR + Supabase `pgvector` + hierarchical parent-child chunking stacks.[^8]
- **Community/Platform**: Reddit (`r/n8n`) & Dify / LLMOps Engineering Blogs
- **Workflow Stage**: Long-Document Contract Analysis & Compliance Checklist Matching
- **Complexity Type**: Essential (cross-clause legal interpretation) sabotaged by Accidental (OCR table mangling & naive vector splitting)
- **Practicality Assessment**: Prototype
- **Memory Failure Mode**: Cross-Reference Severing (chunk boundaries destroy intra-document legal dependencies)
- **Source**: `r/n8n` (*Looking for advice: Automating contract analysis (large PDFs vs Internal Checklists)* & *Automated Contract Review with AI + Google Drive + Supabase*)
- **URL**: https://www.reddit.com/r/n8n/comments/1kl5kte/looking_for_advice_automating_contract_analysis/ | https://www.reddit.com/r/n8n/comments/1mu6jdu/automated_contract_review_with_ai_google_drive/
- **Date**: 2025
- **Verbatim Excerpt**: "Long government or procurement contracts (100+ pages) break naive LLM context windows... Standard chunking destroys legal logic by cutting off definitions, cross-references, or conditions mid-sentence. If a Force Majeure clause references a notice requirement defined 10 pages earlier, splitting them into separate vector chunks guarantees the RAG retriever will miss the connection."
- **Confidence**: High

### EC-09: Visual Workflow Canvases Fail Whenever Final Compliance State Lives Only in a Workflow Run Record
- **Claim**: Production LLMOps postmortems draw a strict architectural boundary for Dify and similar visual builders: they excel at bounded AI orchestration (retrieval, prompt routing, tool calls), but become a production liability whenever a failed run affects money, permissions, or compliance evidence—meaning a custom domain ledger/memory backend must own final state.[^9]
- **Community/Platform**: DEV Community (Engineering Architecture)
- **Workflow Stage**: Cross-Stage Architecture & Compliance Auditability
- **Complexity Type**: Essential (audit trail, transactional integrity, verifiable legal state)
- **Practicality Assessment**: Production-ready (Architectural Rule)
- **Memory Failure Mode**: Ephemeral Run-State (workflow execution logs are not an auditable, versioned legal matter ledger)
- **Source**: ZedIoT — *Dify vs Custom Development: When Visual AI Workflows Actually Work (and When They Don't)*
- **URL**: https://dev.to/zediot/dify-vs-custom-development-when-visual-ai-workflows-actually-work-and-when-they-dont-62h
- **Date**: 2025-08-06
- **Verbatim Excerpt**: "The decision is not 'low code versus code.' It is who owns the final state. If one failed run can affect money, inventory, devices, access, or compliance evidence, the final state should not exist only in a visual workflow run record... Validate in Dify, then extract by boundary."
- **Confidence**: High

### EC-10: Coze/Dify Visual Flows Suffer Silent Failures, JSON Fragility, Probabilistic Branch Leaks, and Zero Provenance
- **Claim**: Chinese builder postmortems across CSDN, Zhihu, and LegalTech research identify four recurring failure modes that turn 10-minute Coze/Dify legal builds into "PPT toys": (1) LLM JSON wrapper text triggering `JSONDecodeError` in downstream Code nodes; (2) probabilistic LLM IF/Else nodes letting high-risk clauses bypass human review; (3) silent workflow termination after renaming upstream variables; and (4) black-box conclusions lacking page/line/statute provenance (`底稿留痕`) during long-horizon legal tasks.[^10]
- **Community/Platform**: CSDN / Zhihu / WaytoAGI / AnduAI Research
- **Workflow Stage**: Multi-Node Legal Workflow Execution & Verification
- **Complexity Type**: Accidental (low-code canvas fragility & ungrounded black-box outputs)
- **Practicality Assessment**: Toy (when unguarded)
- **Memory Failure Mode**: Verification Gap & Goal Drift (目标漂移)
- **Source**: CSDN Coze Pitfalls Postmortems, WaytoAGI Legal Agent Archive & AnduAI *Long-Horizon Legal Tasks*
- **URL**: https://www.waytoagi.com/zh/question/57936 | https://www.anduai.com/research/long-horizon-legal-tasks
- **Date**: 2025–2026
- **Verbatim Excerpt**: "这类平台让‘全员Agent’和十分钟搭建原型变为了现实，但在真正的法律实务落地中，它们往往容易沦为‘PPT玩具’或‘高级DEMO’……通用工作流在面对海量底稿或超长合同时，容易发生‘目标漂移’或上下文过载……输出的结果往往是黑盒生成的，律师或法务无法一键反查该结论对应的是合同的哪一页、哪一行、哪一部法律法规的第几条。"
- **Confidence**: Medium

---

## Architecture Pattern & Survival Matrix / 架构模式与存活率对照

| Platform / Stack | Typical Legal Workflow | Common Node / Tech Pattern | Primary Bottleneck | Survival Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Coze (扣子)** | Contract screening, complaint/letter drafting, judgment summary | `Start → File/Text → LLM (Prompt/RAG) → Code (JSON clean) → IF/Else → End` | Public cloud privacy risk, JSON/branch fragility, silent variable breaks, no Word redline writeback | **Toy → Personal Prototype** |
| **Dify + Custom Wrapper** | Internal SME contract review, legal knowledge Q&A | `Flask/Web UI → Dify Workflow API (SSE pause/resume) → Hybrid RAG + Rerank → python-docx export` | Default PDF/table OCR mangling, fixed-token chunking breaks cross-references, high private-hosting & maintenance cost | **Prototype → Bounded Internal Tool** |
| **n8n (Self-Hosted)** | Client intake, WeChat/WhatsApp → Feishu/Clio sync, deadline alerts | `Webhook/WeCom/WhatsApp → PaddleOCR/LLM triage → Code (AES/schema map) → Clio/Feishu/Supabase` | Brittle PMS/WeCom API glue code, 100+ page PDF context limits | **Production-ready** (for ops glue & intake) |
| **Feishu Bitable + AI** | Law firm case ledger, evidence/party extraction, court deadline reminders | `Bitable Form/WeCom → AI Field Shortcut → Workflow Branch → Bot/Calendar Reminder` | Weak on deep legal reasoning & Word redlining, tied to Feishu ecosystem | **Production-ready** (for case tracking & reminders) |
| **Local Skills + OOXML + MinerU** | Native Word contract redlining, local dossier OCR, offline redaction | `Local Redactor → MinerU OCR → Local/API LLM → OOXML Native Word Comments` | Higher setup friction for non-technical solo lawyers | **Production-ready** (emerging practitioner standard) |

---

## Demo Toy vs. Real Production Gap / 「演示玩具」与「真实生产」的鸿沟

Across both Chinese (WaytoAGI, Juejin, CSDN, Zhihu, GitHub) and English (`r/n8n`, DEV Community) builder communities, the gap between a viral 10-minute legal workflow demo and a workflow a practicing lawyer uses every Monday morning comes down to **five structural chasms**:

1. **Synthetic 1-Page Text vs. Dirty Multi-Modal Dossiers**: Demos paste clean Markdown or 1-page blank contracts (`采购大豆油合同`). Real practice starts with crooked scanned PDFs, WeChat chat screenshots, multi-page pricing/liability tables, and 100+ page cross-referenced agreements where basic OCR and 500-token chunking destroy legal meaning.
2. **Standalone Markdown Summary vs. Native Word Deliverable**: Demos output a chat bubble or a separate summary report. Real lawyers work inside `.docx` with native Track Changes, OOXML comments, and court-ready formatting—requiring zero-corruption round-tripping back to Word.
3. **Stateless Prompt Canvas vs. Auditable Matter State**: Visual workflow canvases treat every run as an ephemeral log. Real legal work is long-horizon and multi-round: facts, client risk tolerance, counterparty redlines, and procedural deadlines evolve over months and require **verifiable provenance** (linking every claim back to exact page, line, exhibit, and active statute).
4. **Probabilistic Routing vs. Deterministic Guardrails**: Letting an LLM drive an `IF/Else` risk gate or emit unvalidated JSON causes silent failures and missed high-risk clauses. Production systems isolate deterministic rules (court eligibility gates, deadline math, schema validation, HITL sign-off) from probabilistic generation.
5. **Cloud Convenience vs. Privilege & Maintenance Cost**: Public cloud Coze bots violate client confidentiality out of the box; conversely, self-hosting Dify + MinerU + Supabase + n8n + custom Flask HITL wrappers creates an infrastructure maintenance burden that solo lawyers and small firms cannot sustain.

---

## Top 3 Takeaways for Lawyer Piggy / 对「小猪律师」的三大核心启示

1. **Own the Persistent Matter Memory Ledger — Never Be Just Another Stateless Workflow Canvas**:
   Builders on Coze, Dify, and n8n keep hitting the exact same wall: *workflow run logs are not legal memory*. Lawyer Piggy's core moat should be a **versioned, provenance-backed Matter Memory** (linking client facts, counterparty positions, WeChat/Feishu intake fragments, exhibits, and exact page/line/statute citations) that persists across weeks of negotiation or litigation—so lawyers never suffer context drift or black-box hallucinations.
2. **Meet Lawyers Where Production Workflows Actually Survive (WeChat/Feishu Intake + Native Word OOXML Output)**:
   Community survival data is unambiguous: **operational glue** (WeChat/Feishu capture, structured case ledgers, deadline alerts) and **native Word OOXML comments/redlines** survive in real firms, while standalone chatboxes die. Lawyer Piggy should ingest passively from the channels lawyers already live in (WeChat/WeCom/Feishu + scanned PDFs via layout-aware OCR) and deliver directly into Word-native comments/revisions and structured filing checklists—eliminating copy-paste friction.
3. **Enforce "Clean-Input" Staged Guardrails & Local-First Privacy by Default**:
   Borrow the highest-signal architecture pattern from real practitioner builds (`EC-03`, `EC-04`, `EC-05`): separate **fact extraction & redaction**, **deterministic eligibility/checklist verification**, and **human-in-the-loop sign-off** into explicit, inspectable stages—never letting raw noisy chat dumps or probabilistic branches skip verification—while supporting local redaction/private data paths so lawyers can trust Lawyer Piggy with privileged client files.

---

## References / 参考来源

[^1]: 花生工具箱 (2025-06-09). *【Coze工作流教程】合同自动审查工作流AI智能体 | 扣子(Coze)搭建【合同/文档审查】工作流实战案例分享*. Juejin. https://juejin.cn/post/7513541464951308338
[^2]: 水木臻 (2024-12-29). *纯法律人从0学AI记录(1)-用coze做了个裁判文书总结助手*. Juejin. https://juejin.cn/post/7453757091138224140
[^3]: 盼哥PyAI实验室 (2026-09-05). *我用 Coze+python 把「律师函」升级成「民事起诉状」：一套能直接接单的 AI 工作流拆解（完整实战）*. CSDN. https://blog.csdn.net/qq_21106275/article/details/156514045
[^4]: `hdhsh125/contract-review-assistant` (2026-06-28). *基于 Flask + Dify Workflow API 的智能合同审查平台*. GitHub. https://github.com/hdhsh125/contract-review-assistant
[^5]: `lilialla/awesome-legal-ai-zh` (2026-12-18). *法律 AI 选型指南（424 仓索引 / 292 仓审阅）*. GitHub. https://github.com/lilialla/awesome-legal-ai-zh
[^6]: 贾克斯的平行世界 (2025-07-10). *拆解飞书AI：知识管理不可替代，多维表格意外突围*. Juejin. https://juejin.cn/post/7525287931138342975
[^7]: Reddit `r/n8n` (2025–2026). *Built a full legal intake pipeline in n8n | PDF extraction → Clio API → retainer generation*. https://www.reddit.com/r/n8n/comments/1rlbcvw/built_a_full_legal_intake_pipeline_in_n8n_pdf/ ; Aliyun Developer Community (2025-10-15). *0代码，用n8n一键打通微信、钉钉与数据库*. https://developer.aliyun.com/article/1685103
[^8]: Reddit `r/n8n` (2025). *Looking for advice: Automating contract analysis (large PDFs vs Internal Checklists)* & *Automated Contract Review with AI + Google Drive + Supabase*. https://www.reddit.com/r/n8n/comments/1kl5kte/looking_for_advice_automating_contract_analysis/ | https://www.reddit.com/r/n8n/comments/1mu6jdu/automated_contract_review_with_ai_google_drive/
[^9]: ZedIoT (2025-08-06). *Dify vs Custom Development: When Visual AI Workflows Actually Work (and When They Don't)*. DEV Community. https://dev.to/zediot/dify-vs-custom-development-when-visual-ai-workflows-actually-work-and-when-they-dont-62h
[^10]: WaytoAGI Community Archive (*法律Agent*). https://www.waytoagi.com/zh/question/57936 ; AnduAI Research (*Long-Horizon Legal Tasks*). https://www.anduai.com/research/long-horizon-legal-tasks
