Schema-Agnostic Knowledge Graph Construction via Hybrid Ontology Discovery for Cyber Threat Intelligence
keywords: Cyber threat intelligence（网络威胁情报）, ontology（本体）, knowledge graph, large language models
## Abstract

## Preliminary
**"An ontology is a formal, explicit specification of a shared conceptualization." (本体是对概念化的形式的、明确的、共享的规范说明)**

| 关键词                        | 含义          | 通俗解释                          |
| -------------------------- | ----------- | ----------------------------- |
| **Formal(形式的)**            | 机器可读、可推理    | 不能只靠人脑理解,必须用计算机能处理的语言写下来      |
| **Explicit(明确的)**          | 概念、约束被显式陈述  | 不靠隐含默契,"客户"的定义必须白纸黑字写清楚       |
| **Shared(共享的)**            | 经群体共识认可     | 不是个人笔记,而是组织/社区内人人遵守的"官方词典"    |
| **Conceptualization(概念化)** | 抽象模型,而非具体数据 | 描述"世界上有哪些类型的事物",而不是"张三上周买了什么" |
一个完整的知识本体通常包含以下组成部分：

| 要素               | 说明      | 示例（电影领域）                         |
| ---------------- | ------- | -------------------------------- |
| **Class（类）**     | 概念的集合   | Movie, Person, Genre             |
| **Property（属性）** | 描述特征的数据 | title, releaseDate, rating       |
| **Relation（关系）** | 类之间的关联  | directedBy, actedIn, belongsTo   |
| **Instance（实例）** | 具体的个体   | "Inception", "Christopher Nolan" |
| **Axiom（公理/规则）** | 约束和推理规则 | 一部电影至少有一个导演                      |

| 概念                        | 回答的问题                          | 结构      | 例子                                        |
| ------------------------- | ------------------------------ | ------- | ----------------------------------------- |
| **Taxonomy(分类法)**         | "这是什么类的东西?归在哪个上级之下?"           | 树状层级    | 生物分类学:界门纲目科属种                             |
| **Ontology(本体)**          | "世界上存在哪些东西?它们之间允许有什么关系?能推出什么?" | 网状,含规则  | "客户可以下单,订单包含商品,取消的订单不能发货"                 |
| **Knowledge Graph(知识图谱)** | "具体到每个实例,事实是什么?"               | 图(节点+边) | "张三(客户)于 9 月 1 日下单了订单 #1024,内含 iPhone 一台" |
| **Schema(模式)**            | "数据库的表怎么建?"                    | 表结构     | 关系数据库的 ER 图                               |
**Taxonomy 回答"是什么、归谁管";Ontology 回答"有什么、能做什么、能推出什么";Knowledge Graph 则是"用真实实例填充后的 Ontology"**。AI Agent 需要全部三层:用 Taxonomy 分类、用 Ontology 推理、用 Knowledge Graph 行动。
为了让 Ontology "机器可读、可推理",W3C 建立了一套标准栈:

| 标准             | 角色   | 通俗理解                                     |
| -------------- | ---- | ---------------------------------------- |
| **RDF**        | 数据模型 | 万物皆"三元组":主语-谓语-宾语(张三-就职于-字节跳动)           |
| **RDFS / OWL** | 本体语言 | 定义类、属性、层级,以及更复杂的公理(如"互斥""传递")            |
| **SPARQL**     | 查询语言 | 图谱版 SQL                                  |
| **SHACL**      | 约束校验 | 用"形状(Shape)"验证数据是否合规,类似数据质量的 JSON Schema |

## I. Introuduction
indicators of compromise(IoC) : 入侵指标
Cyber threat intelligence (CTI) ：网络威胁情报
structured threat information expression (STIX)：结构化信息表达
malware information sharing platform (MISP)：恶意软件信息共享平台
OWL：定义本体类别、属性和层级结构
Schema-Agnostic：不将系统绑定到某一个固定本体
Ontology Typing：将实体或关系映射到正式本体元素
完整的网络攻击活动分析不能只依赖孤立的 IOC。
现有方法捕获孤立的数据点，丢弃了攻击步骤之前的而因果关系，以及将他们联系起来的因果推理。
Notable efforts include the unified cyber ontology (UCO)(统一多个网络安全标准的综合性本体) [7], STUCCO(网络安全知识图谱本体) [8], and MALOnt(面向恶意软件威胁情报的轻量级本体) [9].
不同组织、不同应用场景可能使用不同的本体，没有一个统一 Schema 能够覆盖所有需求。
Schema Dependency-->Challenge 1) How can we extract ontology-aligned knowledge without being tied to a specific schema?(何在不与特定模式绑定的情况下提取与本体对齐的知识？)
decouple extraction logic from schema definitions.
Scalability-->Challenge 2) How can we handle large-scale ontologies that exceed the capacity of prompt-based schema inclusion?(如何处理超过基于提示的模式包含能力的大规模本体？)
dynamically discover and retrieve only task-relevant ontology fragments(仅动态发现和检索与任务相关的本体片段)
Privacy-->Challenge 3) How can we support privacy-preserving CTI analysis with local LLMs?
本地部署开源大模型，减少敏感数据向企业API传输
To this end, we propose ANCHOR (Adaptive Navigation for Cybersecurity Hybrid Ontology Reasoning)（网络安全自适应导航混合本体推理）, a schema-agnostic system that builds a structured threat knowledge graph from unstructured CTI reports.
Contributions：
• We propose *ANCHOR*, a schema-agnostic CTI knowledge graph construction framework that decouples the extraction pipeline from any specific ontology schema, supporting arbitrary OWL/SHACL ontologies at runtime without manual reconfiguration. 
• We introduce *hybrid ontology discovery*, which combines embedding-based semantic search with LLM-guided recursive navigation to retrieve only task-relevant ontologies, integrated with closed-loop SHACL validation to ensure schema-compliant knowledge graphs. 
• We demonstrate privacy-preserving CTI knowledge graph construction with locally deployed open-source LLMs, retaining 99.2% (entity) and 97.8% (predicate) of the best enterprise LLM’s performance.
## II. BACKGROUND
**A. CTI Data Formats and Ontologies**
CTI records adversary **t**actics（战术）, **t**echniques, and **p**rocedures（过程） (TTPs) and IoCs（入侵指标）.
STIX[2]以基于JSON的格式定义了一组域对象（例如，威胁行为者、恶意软件、漏洞）及其关系。
MISP[3]提供了一个协作框架，使用预定义的属性分类法共享IoC。
可信的情报信息自动交换（TAXII）[21]充当在组织之间分发STIX格式数据的传输协议。
![[ANCHOR-1794465703728.webp]]
传统 IOC 导向的数据表达存在一个问题：虽然可以保存大量指标，却不一定能完整表达指标之间的语义关系。见上图。
本体通常用web本体语言（OWL）表示，OWL定义了类层次结构以及对象和数据类型属性。这些定义通常包括用于结构验证的可选形状约束语言（SHACL）约束，如所需的属性和基数边界。
UCO[7]将多个安全标准（如CyBOK、NIST、MITRE ATT&CK）的概念统一到OWL/SHACL中定义的单个层次框架中，该框架包含数百个类和属性。相比之下，MALOnt[9]提供了一个轻量级的以恶意软件为中心的本体，只有75个类、10个关系和12个属性。
**B. LLM-based Knowledge Extraction**
LLM可以从高性能的威胁报告中提取关键实体及其语义关系
## III. MOTIVATING EXAMPLES
两个方面说明现有方法的局限性
**A. Information Loss in Indicator-oriented Formats**
“In *early March 2024*, security analysts identified a s*pear-phishing campaign* targeting *Southeast Asian financial institutions.* The attacker delivered a *Microsoft Word document* disguised as an *invoice* via *email*. When a user opens the document, a macro *executes to download* a secondary payload from *hxxp://update-check[.]site/loader.exe*. This payload maintained access by creating a *scheduled task* named “WindowsUpdateCheck” and afterward communicated with a command and *control (C2) server at 45.77.23.91 via TCP port 443*. Analysis revealed that these techniques align with the activities of *APT-X*, known for macro-based initial access and invoicethemed lures.”  
在 2024 年 3 月：
某攻击者针对东南亚金融机构，发送伪装成发票的 Microsoft Word 文档。
当用户打开文档后：
1. 宏代码执行。
2. 宏代码从恶意网站下载第二阶段载荷。
3. 载荷创建 Windows 计划任务，实现持久化。
4. 随后与 C2 服务器建立通信。
5. 分析人员发现，这些攻击技术与 APT-X 的活动特征相符。
指标导向格式记录：
• Indicators:
– URL: “update-check[.]site” 
– IP: “45[.]77[.]23[.]91”
– File: “loader.exe”
• Objects: 
– Scheduled Task: “WindowsUpdateCheck”
– Identity: Financial Sector 
• Relationships:  
– Attributed-to APT-X
攻击行为之间的联系和攻击归属的推理依据丢失。
**B. Limited Scalability of Prompt-Based Schema Inclusion**
Recent LLM-based methods map entities to ontologies using *prompt-based schema* inclusion, which embeds the entire class list directly into the input prompt.
Context Exhaustion（上下文耗尽）、Precision Degradation（精度下降）、Maintenance Burden（维护负担）。
缺乏结构验证。
## IV. ANCHOR DESIGN
![[ANCHOR-1794468910476.webp]]
**A. System Overview**
**B. Schema-Agnostic Extraction**
通用实体关系抽取
1) Input Preprocessing: recursive characterbased splitting strategy 递归字符分割策略
按照以下优先级寻找分割位置：
 Paragraph boundaries：段落边界。
 Sentence boundaries：句子边界。
 Word boundaries：单词边界。
2) Knowledge Extraction: 
<mark style="background: #FFB8EBA6;">Entity extraction</mark>：使用专用LLM从分片中提取命名实体（a concrete object or referent in the text）
Each extracted entity is represented as a tuple (name, type hint, properties), where *type hint* is a short phrase that guides ontology class search, and properties captures clearly stated literal attributes (e.g., implementation language, alias, first-seen date).
Name Normalization：使用规范化后的 Key 进行跨 Chunk 统一，避免将同一实体重复记录。
<mark style="background: #FFB8EBA6;">Coreference resolution（共指消解）</mark>：The LLM replaces anaphoric references（回指引用） (pronouns（代词）, role descriptors, near-demonstratives（近指示词）) with the corresponding canonical entity name from the unified list, reducing misattributed or missing relations caused by unresolved anaphora.
<mark style="background: #FFB8EBA6;">Triplet extraction（三元组提取）</mark>：
两阶段设计：entities first, relations second
应对两个问题：subject-bias 主语偏好（过度生成突出实体的关系，而忽略不太突出的实体）；dangling references 悬空引用（最终清单中缺少关系端点）
两类三元组：
ObjectProperty Triplets：$(e_s,p,e_o)$ 例如：$(Trojan.Bemstour,exploits,CVE\text{-}2019\text{-}0703)$并且会保存对应的原始证据句，供后续本体映射使用。实体-关系-实体 关系具有方向
DatatypeProperty Triplets：$(e,p,literal)$ 例如：$(DoublePulsar,alias,"Backdoor.DoubleParser")$ 实体-属性谓词-具体字面值
3) Post-processing and Filtering：

| 步骤                | 作用             | 示例           |
| ----------------- | -------------- | ------------ |
| IoC Detection     | 识别 IOC 并修正类型提示 | IPv4、SHA-256 |
| Noise Filtering   | 去除非实体信息        | 时间表达、过短字符串   |
| Duplicate Removal | 合并重复实体和关系      | 合并相同规范化 Key  |
**C. Hybrid Ontology Discovery**
将抽取的三元组与正式的本体类别对齐。
Hybrid ontology discovery provides this alignment through a uniform tool-based interface between the LLM agent and any OWL/SHACL ontology.
1) **Entity Ontology Typing:**
![[ANCHOR-1794796945062.webp]]

| 算法阶段   | 要解决的问题                  | 使用的信息              |
| ------ | ----------------------- | ------------------ |
| Step 1 | 能不能快速找到合适的本体元素？         | Embedding 相似度、关键词等 |
| Step 2 | 如果全局搜索不可靠，应当到本体的哪个分支寻找？ | LLM、类别描述、继承结构      |
| Step 3 | 在找到的分支内，哪个具体属性最合适？      | 局部属性集合、语义和类型信息     |
相似度用的是余弦相似度
**D. Knowledge Graph Construction with SHACL Validation**
找到正确的本体类别和属性，不代表最终知识图谱一定满足该本体的结构要求。

| 阶段                        | 解决的问题                     |
| ------------------------- | ------------------------- |
| Hybrid Ontology Discovery | 某个实体或谓词应该映射到哪个 URI？       |
| SHACL Validation          | 使用这些 URI 构建的知识图谱是否满足结构约束？ |
SHACL （Shapes Constraint Language）它用于描述和验证 RDF 图中的结构约束。可以把它简单理解成：为知识图谱定义一套需要满足的检查规则。
ANCHOR 不是要求 LLM 重新构建整个知识图谱，而是让它针对违反约束的部分重新调用合适的 Ontology Discovery 工具。
三次之后还没修正成功怎么办？ 保留该实体及其映射类型，同时添加 Validation Warning。

![[ANCHOR-1794798155988.webp]]
## EVALUATION
Setup:
We use a benchmark provided by CTINexus , consisting of 149 CTI reports with manually annotated entities, triplets, and ontology type labels.
149 篇 CTI Reports
包含人工标注的实体、三元组以及对应的本体类型标签。
每篇 CTI 报告提供原始威胁情报文本，用于识别：
- **Entity**：恶意软件、威胁组织、漏洞、攻击工具等。
- **Triplet**：由主体、关系和客体组成的语义关系。
- **Ontology Type**：实体对应的 Class URI、关系对应的 Property URI。
原始benchmark仅支持小规模MALOnt（本体模式），我们额外扩展type label，使用更大规模的UCO和STIX2.1。
模型：GPT-5.4, Claude-Sonnet-4-6, and Gemini-3.1-flash 生成候选本体标签，人工检查冲突
最终生成GroundTruth
![[Hybrid Ontology Discovery For CTI-1796865054842.webp]]
**A. Ontology Typing Performance**
 实体本体类型映射![[Hybrid Ontology Discovery For CTI-1796865096402.webp]]
 随着本体规模变小，ANCHOR 的优势明显缩小。
谓词本体类型映射
![[Hybrid Ontology Discovery For CTI-1796865161256.webp]]
实体类型映射通常能够利用实体名称与类别描述的语义相似度；而谓词映射还需要考虑主语、宾语、本体属性的 Domain/Range，以及关系方向。