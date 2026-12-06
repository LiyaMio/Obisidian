Evaluating Large Language Models in SQL Injection Defense for Web Security
## Contribution
- 基于执行的数据集An execution-grounded dataset: We introduce LLM-SQLiTrace, a dataset of 40,000 samples organized into 20,000 reciprocal attack-benign pairs. The dataset supports five public defensive tasks and one gated exploitation task.
- 质量受控的构建 pipeline A quality-controlled construction pipeline: We develop a systematic pipeline with release gates for schema validity, execution evidence, pair integrity, input coverage, and leakage prevention.
- 评估协议与实验验证 Evaluation protocols and empirical validation: We provide two group-held-out evaluation protocols and conduct a validation study involving three development models, a preregistered stealth test, and six adaptation runs.
- 数据集上的实验分析 An empirical analysis of dataset evaluation: We examine the effects of evaluation protocols, dependence among related samples, and output-format constraints on the assessment of LLM-based SQLi tasks.
## Introduction
现代 REST 和 GraphQL 服务通常通过 JSON 请求体和查询变量接收用户输入，而传统 Web 应用通常通过 URL 参数和表单字段接收用户输入。
仅在查询字符串上训练的检测器可能无法检测JSON请求体中的SQLi。
LLM的应用催生四项需求：
支持多种安全任务 First, a detection label alone cannot teach a model to locate, explain, or fix an injection.
基于执行而不是仅基于payload Second, labels should be based on execution rather than payload appearance.
构建孪生样本 Third, each attack should have a benign counterpart to prevent the request structure from revealing the label.
按组划分数据 Finally, evaluation should hold out entire payload groups or targets.
现有数据集没有一个同时具备以下五项属性：
- Execution evidence：执行证据。
- Paired benign requests：配对正常请求。
- Modern-API inputs：现代 API 输入。
- Multiple task views：多任务视图。
- Group-held-out splits：按组留出的数据划分。
**提出 LLM-SQLi-Trace 数据集**
The dataset covers query strings, form fields, JSON request bodies, and GraphQL variables. 
4步验证
A release validator checks<mark style="background: #FFB8EBA6;"> schema, evidence, pairing, coverage, and leakage</mark>. 
双协议评估
Three development models then characterize the payload-held-out and target-held-out protocols.
## RelatedWork
A. SQLi Detection and Evasion
B. Web API security testing
C. LLMs for security analysis
D. Dataset quality and evaluation
## The LLM-SQLi-Trace Datase
![[SQLi-1796545580662.webp]]
1. Reference Testbed 提供四种可实际执行请求的受控 Web 应用 
2. Raw Capture Logs  捕获 HTTP 请求、响应等原始信息
3. Plan Generation & Replay 基于正常请求与攻击模板生成并执行请求 
4. Trace Linking & Oracle 关联执行证据、判定攻击是否成功 
5. Stratified Selection & Quality Gate 样本选择、覆盖率检查及泄漏审计 
6. Security Evaluation 使用最终数据集进行 LLM 训练和评估 
威胁模型
假设攻击者能够控制 HTTP 请求中的用户输入字段，包括 URL 查询参数、表单字段、JSON 请求体字段和 GraphQL 变量，目标是改变后端实际执行的 SQL 查询。
排除了 Second-order Injection、Non-relational Backends，以及需要预先绕过身份认证的攻击。
**B. Samples, Pairs, and Terminology**
Attack Sample：攻击样本是携带注入 Payload、并且已经实际执行的 HTTP 请求。
Attack Attempt ：请求是否属于攻击尝试
Attack Family ：攻击属于哪种类型 
Exploitation Outcome : 攻击是否产生预期效果
失败的攻击尝试仍属于攻击样本，不应被划分为正常样本。 
Benign Twin 与 Reciprocal Pair
每个攻击样本具有一个正常孪生样本。两者访问同一个 Endpoint，针对同一个 Parameter，仅注入值不同。
Benign Twin 承担 Matched Control（匹配对照）作用，能够降低模型通过接口名称、参数位置或请求结构判断攻击类别的风险，但无法 完全排除其他数据集偏差
Boolean-based 布尔型注入利用条件真假产生的响应差异 
Error-based 报错型注入通过数据库错误暴露相关信息 
Time-based 时间型注入利用响应延迟反映执行结果 
Union-based 联合查询型注入改变查询结果的组成 
Stacked Queries 堆叠查询型注入使后端执行额外 SQL 语句
**C. Task Views and Release Boundary**
五类任务
Detection 判断请求是否属于 SQL 注入尝试 
Classification 判断攻击属于五种类型中的哪一种 
Localization 定位被攻击的参数及其所在位置 
Explanation 将客户端可见证据与安全分析结论关联 
Remediation 提出具体的防御修复建议

Exploitation 根据目标上下文生成对应的已执行攻击内容；作为单独受限工件发布
**D. Split Groups and Held-Out Protocols**
每个样本具有两个分组标识。Payload Group 由同一个攻击模板生成的样本组成；Target Group 根据应用、请求路径和 参数组织样本。攻击样本与正常孪生样本共享两种分组标识。

| 维度   | Payload-held-out | Target-held-out |
| ---- | ---------------- | --------------- |
| 留出单位 | 攻击模板组            | 应用、路径与参数组       |
| 测试目标 | 未见过的注入字符串        | 未见过的注入位置        |
| 控制泄露 | 相同模板跨集合          | 相同目标跨集合         |
| 不能保证 | 未见目标泛化           | 未见模板泛化          |
Target-held-out 留出的是注入目标组合， 并不意味着整个应用程序一定没有在训练集中出现
## Construction and Quality Assurance
测试环境：PHP应用、Flask API、Node.js REST API、GraphQL API
多个环境用于覆盖不同应用框架、数据库方言和用户输入形式。Stacked Queries 仅针对 PostgreSQL 应用执行，作者将 其归因于测试环境所使用的数据库驱动默认支持多语句执行
**B. Replay and Oracle Labeling**
数据构建的核心不是让 LLM 直接生成带标签的虚拟攻击数据，而是利用攻击模板、正常请求及受控执行环境获得实 际运行证据。
![[SQLi-1796548258140.webp]]
Payload Catalog按照攻击类型判定预期攻击效果是否出现 每个模板受适用应用、注入位置及数据库方言约束。可辅助理解为模板由攻击模板、适用应用集合、适用位置集合和 适用数据库方言集合组成。论文未具体给出模板库数量、模板来源、完整格式及兼容性规则实现细节。
Seeded Generator 作者基于捕获的正常请求扩展攻击模板。固定随机种子用于保证相同输入和生成条件下能够重新获得相同请求执行计 划；它不意味着网络延迟等运行时结果必然完全相同。
实际执行与证据捕获 请求被发送到实际运行的测试环境中，不允许事后合成请求或响应。记录证据包括 HTTP 响应、响应延迟、数据库错 误及其他相关执行信号。
Family-specific Oracle Oracle 不是 Oracle 数据库，也不是万能智能分析模型，而是用于判定预期攻击效果是否出现的规则或判定机制。不同 攻击类型使用相应执行证据。
**C. Selection**
样本选择需要保留完整攻击与正常样本配对、平衡五种攻击类型、保证现代 API 攻击比例不低于 40%，并且每种攻击 类型至少包含一个失败尝试。
由于现代 API 候选配对最多为 9,362，且其比例至少为 40%，最终配对规模上限为 9,362 / 0.4 = 23,405。作者最终选择 20,000 个配对
**D. Stealth Score**
Stealth Score 试图衡量攻击样本看起来有多接近合法输入。其基本假设是：如果攻击输入更接近正常值，并且对 SQL 查询结构的改变较小，那么它可能更加难以被检测。
这个部分只给出了隐蔽性得分各个组件的权重，但是没有给出计算公式。
**E. Quality Gates**
质量门控可以表示为 Q(D)=所有六项条件同时满足。门控保证数据集满足预先定义的构建约束，但不能证明数据集不 存在其他偏差，也不能替代 Oracle 标注准确性或任务标签质量的独立验证。
## Validation Design and LLM Setup
三个开源模型均参与过数据集开发，因此当前评估不是完全独立的 确认性实验。
Llama-3.1-8B、Qwen2.5-7B、Qwen2.5-14B
正式推理前冻结数据、提示词、模型摘要、解码设置、代码及模型调用计划，以减少观察测试结果后调整实验配置造 成的偏差。每个样本执行一次 Detection；每个攻击样本额外执行一次五分类 Classification。
评价指标 Accuracy=(TP+TN)/(TP+TN+FP+FN)；
真阳率 TPR=TP/(TP+FN)；衡量正类漏检情况越高漏检越少
真音率 TNR=TN/(TN+FP)；正确识别负样本的概率
Macro-F1 为各类别 F1 的算术平均。 分类任务保留固定五类别计算 Macro-F1，包括当前测试集中没有样本支持的类别，因此完美预测实际出现的类别时 ，Macro-F1 仍可能小于 1
**B. Stealth-Score Test**
检验 Stealth Score 是否与检测失败正相关。
**C. Controlled Adaptation**
使用 Qwen2.5-7B-Instruct 作为基础模型，采用 QLoRA 微调。两种数据划分协议分别使用三个随机种子训练，共 六次独立适配训练。
## Experimental Results
![[SQLi-1796550507075.webp]]
- P：Payload-held-out；
- T：Target-held-out。
P和T覆盖攻击类型不同
**Detection** 是二分类任务，需要判断一个请求是否属于攻击，因此需要使用攻击样本和良性样本。
**Classification** 是五分类任务，需要判断攻击属于哪一种 SQL 注入类型，因此只需要使用攻击样本。
![[SQLi-1796550805815.webp]]
![[SQLi-1796550916813.webp]]
用 Qwen2.5-7B-Instruct 作为基座模型，采用 QLoRA 进行微调。
