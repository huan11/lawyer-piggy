# 高优先级真实法律诉求清单 / Prioritized Real Legal Needs Backlog

> **依据 / Grounded In**: `AGENTS.md` Principle #2 (*Real Legal Demand Only*) & 10-Dimension Empirical Research ([report.md](report.md) | [report.en.md](report.en.md))  
> **排序标准 / Ranking Formula**: `痛点烈度 (Pain Severity) × 发生频率 (Frequency) × 记忆护城河杠杆 (Memory Leverage)`  
> **用途 / Usage**: 每一条均可直接转化为 `huan11/lawyer-piggy` 的 GitHub Issue，**无此清单支撑的推测性功能一律不做**。

---

| 优先级 | 编号 | 真实法律诉求（中 / EN） | 来源维度 | 实证代价（Quantified Pain） | 对应记忆断裂 | 最小验收标准（MVP Acceptance） |
| :---: | :---: | --- | :---: | --- | --- | --- |
| **P0** | **RLN-01** | **零核查税·原件强溯源引擎**<br>*Zero-Verification-Tax Provenance-Locked Recall* | `dim06`, `dim07`, `dim10` | 67% 高级法律人认为核查成本超收益；17%–33% RAG 幻觉；2,305+ 全球幻觉判例；国内“3 分钟生成 30 分钟排雷” | Verification Gap | 小猪输出的每一条时间线、金额、证据摘要或引文，**点击 1 秒精准高亮跳转原 PDF 页码/框选或录音时间戳**；无原件支撑强制标为“未核验”。 |
| **P0** | **RLN-02** | **本地优先·特权安全的按案隔离记忆库**<br>*Local-First, Privilege-Safe Matter Vaults* | `dim02`, `dim04`, `dim08`, `dim10` | *U.S. v. Heppner* (2026) 裁定云端消费 AI 失特权；《律师法》第 38 条倒逼每份手工脱敏 5–15 分钟 | Confidentiality & Media Fragmentation | 原始案卷与记忆图谱 100% 本地存储（开放可读格式），支持本地模型/私有化推理，严禁跨案串味与第三方训练。 |
| **P0** | **RLN-03** | **多模态碎片进件与自愈证据目录/时间线**<br>*Multimodal Messy Intake → Self-Healing Timeline & Exhibit Index* | `dim01`, `dim02`, `dim07` | 微信记录整理 3–8h 至 2–3 天；手动 Bates/证据目录 60+h；“挤牙膏式补证”引发通宵重编页码噩梦 | Media Fragmentation & Verification Gap | 拖入微信截图/语音/歪斜扫描件/银行流水，自动生成统一时间线与双坐标索引（`[卷号-页码]` / Bates）；中途插删证据自动重算全部目录与文书引用页码。 |
| **P0** | **RLN-04** | **15 秒极速“单案记忆闪回”面板**<br>*<15-Second Instant Matter-State Recall* | `dim04`, `dim05`, `dim09` | 每次打断 23 分 15 秒恢复；同时挂 15–50 案认知过载；律师在电话/微信突发提问前手忙脚乱 | Context Switching | 点开任意案件，15 秒内呈现“核心事实 + 最新进展 + 未决待办 + 对方软肋 + 上次沟通承诺”，所有条目带原件锚点。 |
| **P1** | **RLN-05** | **跨渠道被动期限捕获与零疏漏雷达**<br>*Passive Multi-Channel Deadline & Obligation Radar* | `dim04`, `dim05` | 28.5%–34%+ 美国执业索赔源于漏期；中国漏期触发证据失权与停业；90% 难在续约前 30 天找合同，流失 8.6%–11% 价值 | Verification Gap & Context Switching | 静默扫描传入的传票、举证通知、合同续约条款与聊天约定，自动提取法定/约定节点并反向推送原件依据确认，无需手工填表。 |
| **P1** | **RLN-06** | **同录/BWC 音视频 vs. 书面笔录自动比对**<br>*Spoken Media (同录/BWC) vs. Written Transcript Auto-Diff* | `dim02`, `dim01` | 刑辩 100+ 小时同录盲听；LA County 800+ 小时 BWC；中国法庭强制微信语音逐字转写配原音频 | Media Fragmentation & Verification Gap | 自动对齐音视频逐字稿与书面讯问笔录/起诉书，一键标出删减、篡改与时间差矛盾，并定位到精确秒数。 |
| **P1** | **RLN-07** | **跨文件条款/定义一致性与版本血缘图谱**<br>*Cross-Document Clause Consistency & Negotiation Rationale Lineage* | `dim03`, `dim04` | 交易律师每周手工校对 ~10h、>35% 截稿前跳过核对；微信/邮件多轮修订丢弃“为什么这么改” | Verification Gap & Cross-Case Amnesia | 跨主协议、定义表、披露函与中英文对照自动检测定义漂移/交叉引用断裂，并沿版本链自动留存每次妥协的商业理由（Why）。 |
| **P1** | **RLN-08** | **从律师修改痕迹中生长的“个人执业记忆”**<br>*Passive Craft & Local-Court Tendency Memory from Lawyer Edits* | `dim06`, `dim08`, `dim10` | 律师每周浪费 5–6h 找旧文书；50% 知识不在 DMS；垂直 AI 缺乏地方合议庭隐性尺度 | Cross-Case Amnesia | 零手工录入——自动观察律师对文书/证据目录的删改与批注，沉淀其个人风格、常用抗辩模块与特定法院/法官倾向，新案主动轻声闪回。 |
| **P2** | **RLN-09** | **法规/司法解释时效自动预警与旧模板体检**<br>*Statute & Judicial-Interpretation Freshness Guard* | `dim06`, `dim08` | 中国司法解释“打包清理”与实质冲突失效；美国引证器噪声；旧模板误用导致当庭尴尬 | Verification Gap | 复用历史记忆或旧模板时，自动比对现行有效法条与最新司法解释，高亮标红已废止/修订条款。 |
| **P2** | **RLN-10** | **个人技艺与客户机密严格分离的活交接包**<br>*Privacy-Separated Personal Playbook vs. Living Matter Handover* | `dim08`, `dim04` | 美国 83% 助理 5 年内离职；中国助理离职触发“人走资产失联”与“藏私心理”僵局 | Cross-Case Amnesia | 严格物理隔离「客户机密卷宗记忆」与「脱敏个人执业技艺记忆」：案件可一键导出活交接包给律所，个人脱敏经验随律师终身带走。 |

---

## 建议的第一刀切口（MVP v0.1 Scope）

结合 10 维实证与中美共性，**`RLN-01` + `RLN-02` + `RLN-03` + `RLN-04`** 构成不可拆分的「第一块多米诺骨牌」：
> **把一堆杂乱的本地多模态案卷丢给本地运行的小猪 → 产出 100% 带原件页码/秒数高亮跳转的自愈时间线与证据记忆 → 随时 15 秒极速召回单案全貌。**
