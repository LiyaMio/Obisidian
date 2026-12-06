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
3. Plan Generation & Replay 基于正常请求与攻击模板生成并执行请求 4. Trace Linking & Oracle 关联执行证据、判定攻击是否成功 5. Stratified Selection & Quality Gate 6. Security Evaluation 样本选择、覆盖率检查及泄漏审计 使用最终数据集进行 LLM 训练和评估 图中的 Trace 主要指 HTTP 请求及其执行证据，并不是一个具有完整数据依赖关系的程序执行溯源图。原图没有详细 画出计划生成后请求重新发送至测试环境的反馈路径
