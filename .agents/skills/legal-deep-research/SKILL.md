---
name: legal-deep-research
description: >
  Local multi-agent deep research skill customized for Lawyer Piggy (小猪律师)
  to investigate real legal workflows, accidental vs. essential complexity,
  and authentic lawyer pain points across Chinese and global legal markets.
  Adapted from Kimi's deep-research-swarm for local execution, bilingual
  dual-track search, practitioner-first sourcing, and self-contained bilingual
  Markdown deliverables.
---

# Legal Deep Research (Local Swarm) / 法律深度调研（本地多智能体版）

> Adapted for **Lawyer Piggy (`huan11/lawyer-piggy`)**. Enforces both repository standards:
> 1. **Bilingual-First**: Dual-track Chinese + English search and bilingual Markdown outputs (`report.md` + `report.en.md`).
> 2. **Real Legal Demand Only**: Ground every finding in real lawyer workflows, time logs, and practitioner friction — never generic industry hype.

---

## 1. Output Directory (Local & Parameterized)

All research artifacts MUST be written to the current workspace under:

```text
docs/research/<topic-slug>/
```

For example: `docs/research/accidental-complexity/`.
Ensure the directory exists before writing any file. Never write to `/mnt/agents/output/research/`.

---

## 2. Epistemic Reset & Dual-Track Bilingual Search Rules

Before any synthesis or claim generation:
1. **Check current local date** via shell (`date`) and treat time-sensitive statistics (e.g., 2024–2026 reports) with explicit year labels.
2. **External-Evidence-First**: No factual claim before retrieving and reading primary/practitioner evidence.
3. **Dual-Track Bilingual Search (MANDATORY)**:
   - Every research dimension MUST search in **both Chinese and English**.
   - **Chinese track**: China legal practice (WeChat fragmented evidence, scanned PDFs, court e-filing/evidence lists, Zhihu/Xiaohongshu lawyer logs, local bar practice notes, Chinese legal AI user reviews).
   - **English track**: Global legal practice (Clio Legal Trends Report, ABA Legal Technology Survey, Thomson Reuters Future of Professionals, Reddit `r/lawyers` / `r/LawFirm` / `r/paralegal`, Lawyerist, Harvey/CoCounsel user reviews).
4. **Inline Citations**: Every key claim MUST include inline source citations `[^n]` mapped to verifiable URLs and dates.

---

## 3. Practitioner-First Source Hierarchy

Unlike generic macro-industry research, **accidental complexity lives in daily trenches**, not PR press releases. Prioritize two complementary tiers equally:

- **Tier A — Quantitative Benchmarks (Macro Grounding)**:
  - Clio Legal Trends Reports, ABA TechReport, Thomson Reuters legal surveys, bar association statistics, court efficiency studies (verifying billable vs. non-billable hours, time spent on admin/review/search).
- **Tier B — Frontline Practitioner Evidence (Micro Reality)**:
  - Practicing lawyer discussions & workflow post-mortems (Reddit `r/lawyers`, `r/LawFirm`, `r/paralegal`, Zhihu, Xiaohongshu, legal practice blogs, legal-tech product reviews & complaints).
- **Strictly Avoid**: SEO content farms, generic "AI will revolutionize law" PR fluff, and unverified market-size hype.

---

## 4. Workflow Pipeline (Local Swarm)

```text
Phase 0: Scope & Output Setup (docs/research/<topic-slug>/)
  │
  ▼
Phase 1: Quick Bilingual Landscape Scan (3–5 coarse searches)
  │
  ▼
Phase 2: Lock 10 Workflow-Anchored Dimensions (see Section 5)
  │
  ▼
Phase 3: Parallel Deep Dive (10 sub-agents in parallel, 6–10 bilingual searches each)
  │        → Save dim01.md .. dim10.md
  ▼
Phase 4: Cross-Verification & Conflict Zone Audit
  │        → Save cross_verification.md (High / Medium / Low / Conflict Zone)
  ▼
Phase 5: Targeted Validation (optional, only for critical Conflict Zone / Low Confidence items)
  │
  ▼
Phase 6: Cross-Dimension Insight Extraction (≥5 non-obvious structural insights)
  │        → Save insight.md
  ▼
Phase 7: Self-Contained Bilingual Report & Real Legal Needs Backlog
           → Save report.md (简体中文), report.en.md (English), real-legal-needs.md
```

---

## 5. Preset 10 Dimensions for "Accidental Complexity in Legal Work"

When researching lawyer accidental complexity, anchor Phase 2 to these 10 practice-grounded dimensions (preventing drift into generic financing/policy reports):

1. **`dim01` — Civil & Commercial Litigation: Multimodal Fragmented Intake** (WeChat chats, voice notes, crooked photos, scanned PDFs, bank statements).
2. **`dim02` — Criminal Defense: Massive Case Files & Contradiction Hunting** (hundreds of volumes, interrogation transcripts vs. physical evidence, timeline reconstruction).
3. **`dim03` — Non-Litigation / Corporate / M&A: Version Hell & Cross-Document Checks** (redlines, due diligence data rooms, clause consistency, comment tracking).
4. **`dim04` — In-House Counsel & Retainer Lawyers: High-Frequency Ad-Hoc Advice & Compliance Memory** (fragmented business requests, tracking prior legal opinions, contract renewals).
5. **`dim05` — Context Switching & Multi-Case Overload** (juggling 15–30+ active matters, mental warm-up cost per switch, scattered client threads).
6. **`dim06` — Legal Research, Statute Validity & Judge/Court Tendency Recall** (verifying repealed/amended rules, locating relevant precedent, recalling prior court preferences).
7. **`dim07` — Evidence Indexing, Citation Traceability & Hallucination Anxiety** (exhibit catalogs, page/timestamp mapping, zero-tolerance verification before court).
8. **`dim08` — Cross-Case Amnesia & Knowledge Handover Loss** (why 10 years of craft stays trapped in folders/brains, associate turnover & briefing overhead).
9. **`dim09` — Global vs. China Quantitative Time-Drain Comparison** (billable vs. non-billable hours, Clio/ABA/Thomson Reuters metrics vs. Chinese lawyer daily logs).
10. **`dim10` — Why Existing Legal AI Still Fails to Kill Accidental Complexity** (real user complaints on Harvey, CoCounsel, LexSeek/法索AI, Deli/得理, and general LLMs).

---

## 6. Sub-Agent Evidence Card Format (MANDATORY)

Each Phase 3 sub-agent runs **6–10 targeted bilingual searches** (no keyword recycling) and writes `docs/research/<topic-slug>/dim{NN}.md`. Every evidence entry MUST include these lawyer-specific fields:

```markdown
- **Claim**: [Specific finding with inline citation [^n]]
- **Workflow Stage**: [Intake / File Review / Evidence Prep / Legal Research / Drafting / Client Comms / Pre-Trial / Archiving]
- **Complexity Type**: [Accidental | Essential (flagged if misclassified)]
- **Time & Pain Cost**: [Concrete hours/frequency/error consequence, quantified where available]
- **Memory Failure Mode**: [Media Fragmentation | Context Switching | Verification Gap | Cross-Case Amnesia | Other]
- **Market Scope**: [China | US/Global | Both]
- **Source**: [Publication / Community / Report Name]
- **URL**: [Direct URL]
- **Date**: [YYYY-MM-DD or YYYY]
- **Verbatim Excerpt**: "[Exact quote or data point — no paraphrasing]"
- **Confidence**: [High | Medium | Low]
```

---

## 7. Cross-Verification, Insights & Self-Contained Deliverables

### Phase 4 — `cross_verification.md`
Classify findings into 4 tiers:
- **High Confidence**: Confirmed by ≥2 independent sources/dimensions with consistent evidence.
- **Medium Confidence**: Confirmed by 1 authoritative report or detailed first-hand practitioner account.
- **Low Confidence**: Single weak/anecdotal claim requiring caution.
- **Conflict Zone**: Statistical disagreements, China vs. Global structural divergence, or temporal discrepancies (explicitly analyzed, never hidden).

### Phase 6 — `insight.md`
Extract **≥5 non-obvious cross-dimension insights** (each supported by ≥2 dimensions) explaining *why* accidental complexity persists and *where* a "Lawyer Memory" architecture creates unfair advantage over one-off chatbots or rigid forms.

### Phase 7 — Final Bilingual Deliverables (No External Writing Skill Needed)
Produce three Markdown files directly in `docs/research/<topic-slug>/`:
1. **`report.md`** (简体中文，顶部带 `简体中文 | [English](report.en.md)`): Full evidence-backed synthesis separating Verified Findings, Conflict Zones, and Derived Insights, with `[^n]` citations.
2. **`report.en.md`** (English, top switcher `[简体中文](report.md) | English`): Full equivalent English report.
3. **`real-legal-needs.md`** (Bilingual table): Prioritized backlog of concrete, verifiable **Real Legal Needs** ranked by pain severity × frequency × memory leverage — ready to be converted directly into GitHub Issues under `huan11/lawyer-piggy`.

---

## 8. Core Guardrails

1. **Everything is a file**: Write full research outputs to `docs/research/<topic-slug>/`; keep chat replies concise status updates.
2. **Never invent numbers or URLs**: If a metric is unverified or unavailable, explicitly mark it as a gap.
3. **Never confuse Essential with Accidental**: Highlight when a task is truly Essential Complexity (legal judgment, strategy, accountability) that Piggy must respect rather than automate away.
4. **Privacy Red Line**: Never include any unredacted private client data in this public repository.
