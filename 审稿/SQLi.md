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
