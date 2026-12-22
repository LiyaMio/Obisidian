 #本体论
 开源 Semantica：让工业 Agent 的每一次决策都有“来龙去脉”
 https://mp.weixin.qq.com/s/o8Ts2rT7AYLbualDfNJ_Lg?scene=1&click_id=506251819
 **Semantica 不是另一个知识图谱数据库，而是一层位于 Agent 与数据之间的 Graph-Native Context Runtime：把事实、关系、规则、时间、决策、证据和历史经验，组织成可查询、可推理、可追溯的上下文。**
## 02｜Semantica 的核心：Context Graph
官方对 ContextGraph 的定义很直接：带时间有效区间的、线程安全的内存 Property Graph，节点代表实体，边表示关系，并能与向量检索组合成混合搜索——向量检索负责“找到可能相关的东西”，图负责回答“这些东西之间是什么关系”。分工一句话说清：Embedding 负责召回，Graph 负责理解关系，两者不是竞争关系。
 