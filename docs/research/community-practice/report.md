# WaytoAGI 与海内外律师社区公开实战资料深度调研报告

简体中文 | [English](report.en.md)

> **项目**：小猪律师（Lawyer Piggy） · 社区实战与野生工作流调研（第二轮）  
> **完成日期**：2026-12-28  
> **证据底座**：8 个社区维度（[comm01.md](comm01.md) – [comm08.md](comm08.md)）、80 张实证卡片、交叉验证审计（[cross_verification.md](cross_verification.md)）与跨社区洞察（[insight.md](insight.md)）  
> **前序基线**：[第一轮 · 律师工作的偶然复杂度调研](../accidental-complexity/report.md)

---

## 执行摘要

本轮调研全面盘点了 **WaytoAGI（通往AGI之路）** 法律专区、国内 AI 构建者社区（掘金/CSDN/即刻）、一线律师社区（知乎/小红书/天同诉讼圈/无讼/iCourt/尚权/泰和泰）、海外律师社区（Reddit `r/LawFirm` / `r/Lawyertalk` / `r/legaltech` / `r/ObsidianMD` / `r/paralegal`、Legaltech Hub）以及 GitHub 开源法律生态，得出五个颠覆直觉的实战结论：

1. **WaytoAGI 等泛 AI 社区存在巨大的“法律生产级真空”**：对 `waytoagi.com` 11 个规范页面的实测显示，约 **80%** 内容停留在入门/玩具级（通用三方提示词、C 端问答机器人、过时模型列表），仅 **20%** 达原型参考（如 CRISPE + Kimi 版本化提示词库“箓/符”），**针对复杂诉讼与多卷阅卷的生产级工作流为 0**[^1]。
2. **学术微调法律大模型已全面停更，存活开源项目转向“确定性工作流 + 离线版面溯源”**：GitHub 上曾经高星的中文法律 SFT 模型（`ChatLaw` 7.7k、`LaWGPT` 6.1k、`DISC-LawLLM` 等）均在 2024.05–2025.05 停更；活到 2026 年 12 月的垂直项目仅剩 `OpenContracts` (1.6k)、`docassemble` (1.0k) 与国内诉讼可视化技能套件 `new-litigation-visualization`[^2]。同时，对 424 个中文法律 AI 仓库的审计证实一线正从云端 Coze/Dify 撤离，转向**本地 `MinerU` OCR + 原生 Word OOXML 批注写回**[^3]。
3. **中美极客律师都在自发 DIY“本地 NotebookLM”，但全部卡死在“30 天弃坑悬崖”**：美国律师在 64GB–128GB Mac Studio 上拼装 `Ollama + AnythingLLM`[^4]；中国律师拼装 `Wemory 微信导出 + 正则脱敏 + Obsidian/AnythingLLM` 或 `Kimi + DeepSeek-R1` 双模型接力[^5]。然而无论飞书/Notion 30 案看板还是 Obsidian 双链库，只要要求手工填表/维护 YAML/修补 OCR，**30 天内必退回 Word + 本地文件夹**[^6]。
4. **顶级诉讼律师的案件记忆是“四层联动矩阵”，绝不是扁平文本摘要**：天同、尚权、无讼等一线实务圈均采用 `原始坐标 [卷号-页码] → 多轴事实矩阵（按时间/主体/请求权/阶段透视）→ 规范骨架（请求权基础/证据屋）→ 可视化与复盘`[^7]。
5. **真实付费甜点区间已浮出水面**：海外单干/小所律师爽快自掏腰包在 **$20–$200/月**（Claude 起草 + ChatGPT 检索 + 核心工具），强烈抵制 **$399–$1,200+/月** 的独立套壳法律 AI；国内则极度反感需要手工打标签的昂贵“吃灰”系统[^4][^7]。

---

## 一、WaytoAGI 法律专区全量拆解（专题聚焦）

通过直接核验 WaytoAGI 官网（`waytoagi.com`）与知识库公开归档（见 [comm01.md](comm01.md)），其律师/法律内容呈现明显分层：

| 层级 | 占比 | 代表案例与页面 | 真实可用性评估 |
| --- | :---: | --- | --- |
| **原型参考级（Prototype）** | ~20% | • 潘帅 & 陶力文律师：多轮“谈话方案” + CRISPE 框架 + Kimi 版本化提示词库（“箓/符”，`qa/93609`）<br>• 法务标准化合同要素提取 / Coze 模板合同机器人（合同嗖嗖、百度 39 要素提取） | 对单点咨询与标准化合同初筛有启发；但仍需律师每次手工喂上下文（“重新念符”），无持久案件记忆。 |
| **入门/玩具级（Toy）** | ~80% | • 通用三方协议提示词（`prompts/125`）<br>• C 端问答机器人（法小理 `agents/485`）<br>• 抽象 Action Logic / 学术 Agent 综述（`qa/57936`）<br>• 2023–2024 过时法律大模型清单 | 无法应对真实卷宗、多轮质证、扫描件与执业保密义务；面对律师在 `qa/48635` 明确求推荐“基于中国法条与判例起草合同的工具”，社区甚至只能给出泛泛套话与英文 C 端 App（`AI Lawyer`）。 |
| **生产级诉讼/阅卷流** | **0%** | 缺失 | **巨大空白**：无多卷扫描件 OCR、无证据页码溯源、无跨案记忆沉淀。 |

---

## 二、海内外主流社区全景对照

| 社区生态 | 律师正在用的野生打法 | 真正存活下来的部分 | 集体崩溃 / 弃坑的断裂点 |
| --- | --- | --- | --- |
| **Coze / Dify / n8n 极客圈**（`comm02`） | 合同审查 ChatFlow、民事起诉状 5 节点流、裁判文书摘要助手、飞书/企微机器人 | 确定性行政胶水（飞书多维表格台账/期限提醒、自托管 n8n 进件路由 + 人工审核门禁） | 100+ 页红章 PDF OCR 崩溃、固定分块切断交叉引用条款、无原生 Word 修订写回、无页码/法条溯源 |
| **知乎 / 小红书 / 即刻**（`comm03`） | Kimi（长文本提取）+ DeepSeek-R1（推理质证）双模型接力 + Mermaid 时间线；微信导出（`Wemory`）+ 正则脱敏（`张三→A某`） | 轻量脱敏、分段提取、多维度风险清单 | 数字漂移（`万分之五→千分之五`）、截图说话人错位、飞书/Notion 30 案看板 30 天内因手工录入过重沦为“僵尸看板” |
| **天同 / 无讼 / iCourt / 尚权 / 泰和泰**（`comm04`, `comm05`） | 4 层坐标联动阅卷笔录、请求权基础骨架、本地隔离脚本 2 天挖穿 6.46 亿行 Excel + 2,000 万条微信记录 | 本地确定性脚本处理海量结构化证据；泰和泰提出双效期治理字段（`source_checked_on` vs `applicable_as_of`） | 半真半假引文幻觉、法条时间盲区（民法典 vs 旧合同法）、“把合同审死”、Alpha 需合伙人手工打标签导致“吃灰” |
| **Obsidian / Notion 第二大脑圈**（`comm05`） | 本地 Markdown + 双链（`[[证人]]`/`[[法条]]`）+ `Smart Connections` + 本地 `Ollama/DeepSeek` | 本地数据主权与隐私安全感、跨案实体图谱理念 | 庭审节奏太快手工记 YAML 跟不上、原生 PDF/Word/音频支持弱、iCloud/坚果云同步冲突、Notion 离线与合规焦虑 |
| **Reddit 海外律师 & Legaltech Hub**（`comm06`） | M365 + Clio + Acrobat + ScanSnap + `$20–$200/月` Claude/ChatGPT；Mac Studio 跑 `Ollama + AnythingLLM` | 轻量单案隔离工作区 + Excel 人工大事记 | 扫描件 OCR 失效、丢失 Bates 页码链接、把文件创建时间误当案发日期、误触发安全拒答；抵制 `$399–$1,200+/月` 套壳软件 |
| **GitHub 开源法律生态**（`comm07`） | `OpenContracts`、`docassemble`、`new-litigation-visualization`、`MinerU`、`RAGFlow`、`AnythingLLM` | 版面级 PDF 框选引用、离线可出庭产物、确定性文档装配 | 学术法律微调模型全面停更；横向开源 RAG 缺乏法律条款层级切分、跨案记忆与开箱即用本地安全（如 Ollama `CVE-2024-37032` 端口暴露） |

---

## 三、对「小猪律师」直接落地的 5 条硬核设计铁律

结合两轮调研（180 张实证卡片），社区一线已经用真金白银和无数弃坑教训，为小猪律师画出了最精准的产品蓝图：

1. **用“四层坐标联动记忆图谱”替代扁平聊天摘要**：底层严格锁定 `(卷号/文件, 页码/BBox, 音频时间戳)` 不可变坐标，上层原生提供 **时间轴 / 主体 / 请求权基础 / 矛盾矩阵** 多轴透视视图，支持一键导出干净的 **Word（原生 OOXML 批注/修订）与 Excel/PPT**。
2. **彻底消灭“30 天录入税”**：零 Docker 配置、零手工 YAML/打标签——直接拖入原始本地文件夹、微信导出包、扫描 PDF 或录音，小猪静默完成防红章 OCR、实体抽取与自愈目录编排。
3. **内置“数字/效期/来源”三重确定性护栏**：
   - 任何金额、比例（防 `万分之五→千分之五`）、日期（严格区分文件元数据日期与案发事件日期）强制高亮绑定原件框选；
   - 借鉴泰和泰治理规范，每条法条/模板记忆内置双效期标签（`source_checked_on` 核验日 vs `applicable_as_of` 适用日）；
   - 无原件支撑强制标“未核验”，提供“一键批准（One-Click Approve）”人工确认门禁。
4. **开箱即用的本地优先与安全隔离**：原生本地运行、默认隔离公网端口（杜绝 DIY `Ollama` 暴露风险）、物理分离**「原始客户机密库」**与**「脱敏个人执业技艺库」**。
5. **定价与开源策略**：**开源本地记忆核心**（透明 Markdown/SQLite 开放格式，瞬间赢得全球开发者与极客律师信任，占领 WaytoAGI 与 GitHub 生产级空白）+ 锚定 **$20–$200/月** 个人/小所高杠杆 Pro 能力与律所私有化部署，降维打击高价套壳软件。

---

## 核心来源索引

[^1]: `waytoagi.com` 11 个规范页面直接核验（`prompts/125`, `agents/485`, `qa/93609`, `qa/48635`, `qa/57936` 等），见 [comm01.md](comm01.md).
[^2]: GitHub 仓库提交历史核验（`ChatLaw`, `LaWGPT`, `DISC-LawLLM`, `OpenContracts`, `docassemble`, `new-litigation-visualization`, `MinerU`, `RAGFlow`），见 [comm07.md](comm07.md).
[^3]: `lilialla/awesome-legal-ai-zh`（424 仓库审计）及掘金/CSDN/GitHub Coze & Dify 法律工作流拆解，见 [comm02.md](comm02.md).
[^4]: Reddit `r/LawFirm`, `r/Lawyertalk`, `r/legaltech`, `r/paralegal`, Lawyerist & Legaltech Hub 实证，见 [comm06.md](comm06.md).
[^5]: 知乎、小红书、即刻一线律师双模型接力、微信导出脱敏及 30 案看板复盘，见 [comm03.md](comm03.md).
[^6]: 中美 DIY 法律栈弃坑复盘与 `CVE-2024-37032` 安全事件，见 [comm05.md](comm05.md) & [comm08.md](comm08.md).
[^7]: 天同诉讼圈、无讼、iCourt/Alpha 评测、尚权刑辩、泰和泰（2026-10）及 2026 年 9 月最高法 AI 纠纷意见，见 [comm04.md](comm04.md) & [comm05.md](comm05.md).
