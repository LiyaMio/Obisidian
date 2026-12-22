 #本体论
 开源 Semantica：让工业 Agent 的每一次决策都有“来龙去脉”
 https://mp.weixin.qq.com/s/o8Ts2rT7AYLbualDfNJ_Lg?scene=1&click_id=506251819
 **Semantica 不是另一个知识图谱数据库，而是一层位于 Agent 与数据之间的 Graph-Native Context Runtime：把事实、关系、规则、时间、决策、证据和历史经验，组织成可查询、可推理、可追溯的上下文。**
## 02｜Semantica 的核心：Context Graph
官方对 ContextGraph 的定义很直接：带时间有效区间的、线程安全的内存 Property Graph，节点代表实体，边表示关系，并能与向量检索组合成混合搜索——向量检索负责“找到可能相关的东西”，图负责回答“这些东西之间是什么关系”。分工一句话说清：Embedding 负责召回，Graph 负责理解关系，两者不是竞争关系。
## 03｜Decision 也应该成为记忆
Semantica 的做法是：Decision 本身就是一个 Graph Node。一次决策带着 scenario、reasoning、outcome、confidence、timestamp 被结构化记录，并且可以继续向外连接——被什么观测触发、依据哪条规则、产生了什么动作、最终结果如何。上一张图右侧的 Decision_328 › Action › Follow-up › Provenance，就是这条链在巡检场景里的样子。
这就是 Semantica 所说的 **Precedent Search**，寻找先例。要特别强调：相似历史不等于当前情况的证明，官方文档也明确提醒，precedent 只能当参考，不能把“相似”误认为“相同”。

于是逻辑闭环成型：Decision › Outcome › Precedent › New Decision。长期运行的 Agent，由此才真正有可能从“保存历史”走向“利用历史”。
## 04｜“你凭什么这么做？”：Provenance 与 Accountable AI
它能还原的是另一条链：Context › Evidence › Rule › Decision › Action › Outcome。
## 05｜不是什么都让 LLM 猜
LLM 负责理解、规划、开放问题、模糊判断；
规则系统负责安全、权限、合规、确定性约束；
图负责关系、状态、上下文；、
Provenance 负责证据。