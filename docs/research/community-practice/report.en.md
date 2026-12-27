# WaytoAGI & Global/China Lawyer Communities: Empirical Field Study of Real AI Workflows

[简体中文](report.md) | English

> **Project**: Lawyer Piggy (`huan11/lawyer-piggy`) · Community Practice & DIY Workflow Study (Round 2)  
> **Date**: 2026-12-28  
> **Evidence Base**: 8 Community Dimensions ([comm01.md](comm01.md) – [comm08.md](comm08.md)), 80 Structured Evidence Cards, Cross-Verification Audit ([cross_verification.md](cross_verification.md)), and Cross-Community Insights ([insight.md](insight.md))  
> **Prior Baseline**: [Round 1 · Accidental Complexity in Legal Work](../accidental-complexity/report.en.md)

---

## Executive Summary

This second-round investigation audited **WaytoAGI (`waytoagi.com`)**, Chinese AI builder hubs (Juejin/CSDN/Jike), frontline Chinese legal circles (Zhihu, Xiaohongshu, TianTong, Wusong, iCourt/Alpha, ShangQuan, Tahota), global lawyer communities (Reddit `r/LawFirm`, `r/Lawyertalk`, `r/legaltech`, `r/ObsidianMD`, `r/paralegal`, Lawyerist, Legaltech Hub), and GitHub's open-source legal ecosystem. Five decisive field findings emerge:

1. **A massive "production vacuum" in WaytoAGI and generalist AI communities**: Direct verification of 11 canonical `waytoagi.com` pages reveals ~**80%** are introductory/Toy (generic prompts, C-end FAQ bots, outdated 2023–2024 LLM lists), only ~**20%** reach Prototype value (CRISPE + Kimi versioned prompt libraries), and **0** production-ready litigation or multi-volume dossier workflows exist[^1].
2. **Academic legal fine-tunes are dead; surviving open-source traction moved to deterministic workflows and layout-faithful citations**: High-star Chinese academic legal SFT repos (`ChatLaw` 7.7k, `LaWGPT` 6.1k, `DISC-LawLLM`) all stalled between 2024-05 and 2025-05, while active Dec 2026 vertical repos are `OpenContracts` (1.6k), `docassemble` (1.0k), and `new-litigation-visualization`[^2]. A 424-repo audit (`lilialla/awesome-legal-ai-zh`) confirms migration from cloud Coze/Dify ChatFlows to **local `MinerU` OCR + native Word OOXML track-changes/comments**[^3].
3. **Both US and Chinese geek lawyers are already DIY-ing "Local NotebookLM" — and hitting the same "30-Day Abandonment Cliff"**: US lawyers run `Ollama + AnythingLLM` on 64GB–128GB Mac Studios[^4]; Chinese lawyers chain `Wemory` WeChat exports + regex redaction + `Obsidian/AnythingLLM` or `Kimi + DeepSeek-R1` relays[^5]. Yet any stack requiring manual schema entry, YAML backlinking, or Docker/OCR babysitting collapses within 30 days back to Word + local folders[^6].
4. **Senior litigators organize case memory as a 4-layer coordinate-pinned matrix, never flat summaries**: Elite Chinese firms (TianTong, ShangQuan, Wusong) and US litigation paralegals converge on immutable `(Volume/Page or Bates)` anchors → multi-axis fact matrices pivotable by Time, Party, Claim Basis, or Procedural Stage → clean court-ready exports[^7][^4].
5. **Clear out-of-pocket willingness-to-pay**: Solo/small-firm lawyers readily pay **$20–$200/mo** for frontier models + core utilities while aggressively rejecting **$399–$1,200+/mo** standalone "legal AI wrappers" and high-friction shelfware KM tools[^4][^7].

---

## 1. WaytoAGI Legal Archive Audit

Direct verification of `waytoagi.com` legal entries (detailed in [comm01.md](comm01.md)):

| Practicality Tier | Share | Representative Artifacts | Field Reality |
| --- | :---: | --- | --- |
| **Prototype** | ~20% | • CRISPE framework + Kimi versioned prompt library ("箓/符", `qa/93609`)<br>• Standardized in-house contract extraction / Coze template bots | Useful for isolated drafting or standard checklists, but requires repeated manual context re-injection with zero persistent case memory. |
| **Toy / Introductory** | ~80% | • Generic tri-party prompt (`prompts/125`)<br>• C-end FAQ bot (`agents/485`)<br>• Abstract Action Logic (`qa/57936`) & 2023–2024 LLM lists | Cannot survive multi-volume scans, cross-examination, or privilege rules; when a practicing PRC lawyer asked for a PRC-law contract tool (`qa/48635`), the archive returned boilerplate and an English consumer app (`AI Lawyer`). |
| **Production Litigation / Dossier** | **0%** | None | Complete greenfield gap for Lawyer Piggy. |

---

## 2. Cross-Community Synthesis Matrix

| Ecosystem | Grassroots DIY Hacks | What Actually Survives | Fatal Breaking Points |
| --- | --- | --- | --- |
| **Coze / Dify / n8n Builders** (`comm02`) | Contract ChatFlows, 5-node civil complaints, judgment summarizers | Deterministic operational glue (Feishu Bitable ledgers, deadline alerts, self-hosted n8n routing + HITL gates) | 100+ page stamped PDF OCR collapse, naive chunking breaking cross-references, no Word OOXML writeback, zero provenance |
| **Zhihu / Xiaohongshu / Jike** (`comm03`) | Kimi (extraction) + DeepSeek-R1 (reasoning) relay + Mermaid timelines; WeChat export (`Wemory`) + regex anonymization | Lightweight redaction, categorized chunking, structured risk checklists | Numeric drift (`0.05%`→`0.5%`), speaker mix-ups in screenshots, 30-case Feishu/Notion "zombie boards" abandoned within 30 days |
| **TianTong / Wusong / Alpha / ShangQuan / Tahota** (`comm04`, `comm05`) | 4-layer coordinate-pinned dossiers, Request-Right skeletons, air-gapped scripts scanning 646M Excel rows + 20M WeChat logs in 2 days | Deterministic local compute on mega-datasets; Tahota's dual validity dates (`source_checked_on` vs. `applicable_as_of`) | Half-true citations, temporal statute blindness, rigid "deal-killing" contract reviews, Alpha KM shelfware ("吃灰") from manual tagging |
| **Obsidian / Notion Second Brain** (`comm05`) | Local Markdown + `[[Entity]]` backlinks + `Smart Connections` + local `Ollama/DeepSeek` | Local ownership, privilege safety, cross-case entity graph vision | Too slow for live court hearings, weak native PDF/Word/audio ingestion, iCloud/sync conflicts, Notion offline/compliance fears |
| **Reddit Global & Legaltech Hub** (`comm06`) | M365 + Clio + Acrobat + ScanSnap + `$20–$200/mo` Claude/ChatGPT; Mac Studio `Ollama + AnythingLLM` | Per-matter local workspaces + Excel chronologies | Broken scanned-PDF OCR, lost Bates links, confusing file dates with event dates, false safety refusals; rejection of `$399–$1,200+/mo` wrappers |
| **GitHub Open-Source Legal** (`comm07`) | `OpenContracts`, `docassemble`, `new-litigation-visualization`, `MinerU`, `RAGFlow`, `AnythingLLM` | Layout-faithful PDF BBox citations, offline court deliverables, deterministic assembly | Academic legal SFT repos stalled; horizontal RAG lacks clause-hierarchy chunking, cross-case memory, and safe defaults (e.g., Ollama `CVE-2024-37032`) |

---

## 3. Five Non-Negotiable Product Rules Derived from Community Reality

Combining Round 1 and Round 2 (180 structured Evidence Cards), frontline communities have drawn an unmistakable blueprint for Lawyer Piggy:

1. **Build a 4-Layer Coordinate-Pinned Memory Graph, Never Flat Summaries**: Anchor every fact to immutable `(File/Volume, Page/BBox, Audio Timestamp)` coordinates, expose multi-axis views (**Timeline / Party / Claim Basis / Contradiction Matrix**), and export cleanly back into **native Word (OOXML comments/redlines) and Excel/PPT**.
2. **Eliminate the "30-Day Entry Tax"**: Zero Docker tinkering, zero manual YAML/tagging—drop messy folders, WeChat exports, scans, or audio in, and let Piggy build and self-heal the case memory passively.
3. **Enforce Triple Deterministic Guardrails (Numbers, Dates, Provenance)**:
   - Highlight and bbox-anchor every figure, rate, and date (never conflating file metadata dates with event dates);
   - Adopt dual validity dates (`source_checked_on` vs. `applicable_as_of`) for statutes and templates;
   - Require confidence-flagged "One-Click Approve" gates and explicit "Unverified" labels when no source anchor exists.
4. **Turnkey Local-First Security**: Local-first by default with zero exposed localhost ports and strict separation between **Raw Privileged Client Vaults** and **Redacted Personal Craft Playbooks**.
5. **Open-Core Trust + Realistic Pricing**: Ship an **open-source, local-first memory core** (transparent Markdown/SQLite formats winning instant global developer and geek-lawyer trust across GitHub and WaytoAGI) paired with **$20–$200/mo** high-leverage Pro tiers and private firm deployments.

---

## Core Source Index

[^1]: Direct verification of 11 canonical `waytoagi.com` pages (`prompts/125`, `agents/485`, `qa/93609`, `qa/48635`, `qa/57936`, etc.), see [comm01.md](comm01.md).
[^2]: GitHub repository commit audits (`ChatLaw`, `LaWGPT`, `DISC-LawLLM`, `OpenContracts`, `docassemble`, `new-litigation-visualization`, `MinerU`, `RAGFlow`), see [comm07.md](comm07.md).
[^3]: `lilialla/awesome-legal-ai-zh` (424-repo audit) & Juejin/CSDN/GitHub Coze & Dify workflow analyses, see [comm02.md](comm02.md).
[^4]: Reddit `r/LawFirm`, `r/Lawyertalk`, `r/legaltech`, `r/paralegal`, Lawyerist & Legaltech Hub practitioner evidence, see [comm06.md](comm06.md).
[^5]: Zhihu, Xiaohongshu & Jike frontline lawyer relays, WeChat export/redaction hacks, and 30-case board post-mortems, see [comm03.md](comm03.md).
[^6]: China & Global DIY legal stack abandonment post-mortems and Ollama `CVE-2024-37032`, see [comm05.md](comm05.md) & [comm08.md](comm08.md).
[^7]: TianTong, Wusong, iCourt/Alpha reviews, ShangQuan, Tahota Law (Oct 2026), and SPC Sept 2026 AI Dispute Opinion, see [comm04.md](comm04.md) & [comm05.md](comm05.md).
