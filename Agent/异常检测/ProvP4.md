[[ProvP4]]| 项目   | 内容                                                                                        |
| ---- | ----------------------------------------------------------------------------------------- |
| 论文简称 | ProvP4                                                                                    |
| 发表会议 | ACM CCS 2026                                                                              |
| 研究领域 | 网络安全、系统溯源、运行时可观测性                                                                         |
| 研究对象 | P4 可编程数据平面                                                                                |
| 核心技术 | 程序分析、代码插桩、溯源图、状态版本化                                                                       |
| 开源代码 | [GUSecLab/ProvP4](https://github.com/GUSecLab/ProvP4?utm_source=chatgpt.com)（论文提供）        |
| DOI  | [10.1145/3830454.3832594](https://doi.org/10.1145/3830454.3832594?utm_source=chatgpt.com) |

## Preliminary
为打破传统的固定封装模式，充分解放数据平面的编程能力，[Nick McKeown](https://zhida.zhihu.com/search?content_id=249061917&content_type=Article&match_order=1&q=Nick+McKeown&zhida_source=entity)领导的斯坦福大学研究团队于2014年提出可编程处理语言P4。借助P4的数据平面编程能力，用户可在网卡、交换机、路由器等网络设备上实现包括VXLAN、MPLS等在内的各种网络协议。
P4语言具有如下三点特性，同时也是P4语言的设计目标。
- 协议无关性：P4语言不与特定网络协议绑定。用户只需根据现网协议支持情况和P4语法要素来实现转发逻辑自定义，可按需加入新协议，也可删去冗余协议。
- 平台无关性：P4语言无需关注底层平台细节。用户能够独立于底层硬件对报文处理功能编程。用户不需要关心底层硬件的细节就可实现对数据包的处理方式的编程描述。前端编译器将P4高级语言程序转换成中间表示IR，后端编译器再将IR编译成目标设备配置。
- 可重构性：P4语言支持在不更换硬件的情况下动态修改数据包处理方式。允许“朝令夕改”，同一台设备可根据现网需求随时重新配置。
**传统网络设备如何工作？**
传统路由器或交换机内部包含两类核心功能：
- **控制功能**：决定数据包应该被发送到哪里。
- **转发功能**：根据已有规则实际处理和转发数据包。
控制平面已经通过路由协议计算出对应的转发规则，数据平面只需要查询转发表，就可以将数据包从 Port 2 转发出去，控制平面不需要为每个数据包重新计算路由。
**SDN（Software-Defined Networking，软件定义网络）：**
将网络控制逻辑与实际的数据转发功能解耦，使网络能够通过软件进行统一管理和编程。
![[ProgrammableDataPlaneAttacks-1795485986569.webp]]
SDN 控制器可以管理多台交换机，统一制定网络策略，并向交换机下发规则。这里的集中是逻辑上的集中，不一定意味着只能使用一台物理服务器。

| 比较维度  | 传统网络      | SDN      |
| ----- | --------- | -------- |
| 控制逻辑  | 分布于网络设备   | 逻辑集中于控制器 |
| 网络视图  | 设备维护各自的视图 | 可以维护全局视图 |
| 策略管理  | 分布式配置     | 集中式软件管理  |
| 数据转发  | 网络设备执行    | 网络设备执行   |
| 控制与转发 | 相对紧密耦合    | 解耦       |
**为什么有了 SDN 还需要 P4？**
传统 OpenFlow SDN 虽然实现了控制平面与数据平面的分离，但交换机所支持的数据包处理能力仍然受到预定义功能的限制。如果我们希望交换机实现一种新的网络协议，或者根据历史数据包的交互状态进行更加复杂的判断，传统固定功能的数据平面就会受到限制。
P4（Programming Protocol-independent Packet Processors）是一种专门用于描述数据包处理逻辑的领域特定语言。
它允许程序员定义：
- 如何解析数据包；
- 如何匹配数据包中的字段；
- 如何修改、转发或丢弃数据包；
- 如何读取和更新内部状态；
- 如何与控制平面交互
![[ProgrammableDataPlaneAttacks-1795486308440.webp]]
SDN 实现了网络控制逻辑的软件化，而 P4 进一步增强了数据平面本身的可编程能力。
## Contribution
(1) the design of a *programmable data plane provenance model*  that captures P4 semantics;
(2) the design and implementation of *ProvP4*, a tool to observe  and reason about security attacks against programmable data planes; 
(3) a comprehensive security and performance evaluations demonstrating the efficacy of our approach.
## 1 Introduction
Programming Protocol-independent Packet Processors (P4), a data plane programming language that enables developers to specify how packets should be parsed, processed, and forwarded.一种数据平面编程语言，使开发人员能够指定如何解析、处理和转发数据包。
现有网络安全分析机制存在三个关键问题。

|问题|具体表现|
|---|---|
|数据平面黑盒化|无法观察内部状态以及状态如何影响决策|
|跨平面交互不透明|无法准确追踪控制平面与数据平面之间的状态依赖|
|传统可观测机制难以扩展|全量记录运行时事件会产生巨大的性能和存储开销|
传统日志能够记录系统做了什么，但未必能够解释系统为什么执行该行为。尤其是在具有持久化内部状态的系统中，当前行为可能受到很早之前发生的状态修改影响。
## 2 Background and Motivation

![[ProgrammableDataPlaneAttacks-1795485386612.webp]]

|过程|涉及组件|作用|
|---|---|---|
|编译与部署|Architecture、P4 Program、P4C|定义交换机能够执行的处理逻辑|
|网络控制|Event Processor、Runtime Client、Runtime Server|管理和调整数据平面|
|数据包处理|Parser、Ingress、Buffer、Egress、Deparser|实际处理网络流量|

|组件|位置|职责|
|---|---|---|
|P4 Runtime Client|控制器|发起管理请求|
|P4 Runtime Server|目标设备侧|接收并执行管理请求，处理相关上报|
**P4 Pipeline.**
为了指定数据平面的数据包处理行为，程序员在程序中指定了三个组件：解析器、控件和去解析器。
- **Parser**：提取数据包头部字段。
- **Control**：使用匹配动作表（MAT）、内存和算术逻辑单元（ALU）处理数据包。
- **Deparser**：重构数据包头部并将数据包发送至网络。
MAT 可以抽象为三个组成部分：$MAT=(K,A,E)$
- K：匹配键（Match Key）。
- A：可执行动作集合（Actions）。
- E：具体表项（Entries）。
**P4 Targets（P4 目标设备）**

|观测层次|面临的问题|
|---|---|
|软件交换机内部|需要针对具体软件实现修改|
|ASIC 硬件内部|底层实现可能不开放|
|FPGA 内部|需要适配硬件逻辑|
|SmartNIC 内部|可能依赖厂商提供的接口|
**P4 State（P4 状态机制）**
P4 提供两种有状态结构（Stateful Constructs）：
1. Tables
2. Externs
**Tables：匹配动作表状态**
Tables 在数据平面是只读的。
这里的只读并不是说表项永远不能变化，而是说数据平面程序不能直接修改这些表项，通常由控制平面进行管理。
**Externs：外部状态组件**
Extern 是 P4 架构提供的一类外部对象接口，可以封装目标设备特定的功能，例如寄存器、计数器和其他专用处理能力。
本文尤其关注 Register。
与 Tables 不同，Register 可以由数据平面程序直接读取和写入。
所有有状态元素必须在编译时显式分配，以避免动态内存分配。
一方面，交换机需要进行高速数据包处理，存储资源必须受到明确控制。
另一方面，由于状态结构在编译时已经声明，ProvP4 可以通过程序分析提前获得部分信息。
**P4 for Security**

|安全应用|可能涉及的运行时状态|
|---|---|
|DDoS 检测|流量统计、历史访问频率|
|链路洪泛防御|链路利用率、流量分布|
|隐蔽信道防御|通信模式及历史特征|
|链路故障检测|链路状态|
|BYOD 策略执行|设备相关安全状态|
|信息流控制|安全标签及访问状态|
**2.1 Motivating Scenario**
NetHCF 是一种基于跳数过滤（Hop-Count Filtering，HCF）的网络安全系统，用于检测 IP 地址欺骗。
它的基本思想是：对于一个合法 IP 地址，其数据包通常经过相对稳定的网络路径，因此可以维护 IP 地址与预期跳数之间的映射关系。
数据平面根据 TCP 握手过程以及数据包的 TTL 信息计算跳数，并将相关更新发送给控制平面。控制平面随后修改匹配动作表中的规则。
![[ProvP4-1795572053146.webp]]
内部污染攻击（State Poisoning Attack）

|序号|操作|具体过程|
|---|---|---|
|①|伪造连接请求|客户端发送伪造源 IP 地址的 TCP SYN 数据包，其 TTL 为 28，对应跳数 \(HC_B\)。|
|②|转发与状态记录|P4 交换机转发握手数据包，并通过内部寄存器记录 TCP 序列号和连接状态。|
|③|跳数计算|TCP 握手完成后，数据平面根据 ACK 数据包中的 TTL 计算跳数，得到 \(HC_B\)。|
|④|内部状态变化|数据平面发现新计算的跳数与历史跳数不一致，相关状态由 \(HC_A\) 变为 \(HC_B\)。|
|⑤|状态上报|数据平面生成 PacketIn 消息，向 SDN 控制器报告跳数变化，控制器据此更新内部映射状态。|
|⑥|流表规则更新|控制器向数据平面下发 MAT Rule 修改指令，使交换机按照新的跳数 \(HC_B\) 执行过滤。|
异常结果不一定意味着当前行为本身存在异常，异常也可能来自该行为所依赖的历史状态。
**2.2 Current Limitations and Opportunities**
![[ProvP4-1795590150499.webp]]
Using the state-of-the-art PicoSDN tool for SDN attack analysis.
Limitation (L1): Incomplete view of internal data plane effects.
Limitation (L2): Lack of stateful investigative capabilities.

| 比较维度  | PicoSDN   | ProvP4      |     |
| ----- | --------- | ----------- | --- |
| 溯源主体  | 交换机       | 交换机、控制器     |     |
| 行为粒度  | 控制平面活动    | 控制平面与数据平面活动 |     |
| 内部状态  | 图中缺少相关状态  | 寄存器、控制平面状态  |     |
| 状态演化  | 图中未明确展示   | 新旧规则的派生关系   |     |
| 跨平面追踪 | 消息与设备关联   | 消息与具体生成活动关联 |     |
| 调查深度  | 追踪至消息来源设备 | 深入数据平面内部状态  |     |
Figure 3 对比了 PicoSDN 与 ProvP4 在可编程数据平面攻击场景下的溯源分析能力。传统 PicoSDN 只能从异常流表规则追踪至控制平面事件监听活动、PacketIn 消息及其所属交换机，无法进一步解释消息的内部生成机制。ProvP4 通过引入数据平面处理活动、内部寄存器状态、控制平面状态对象以及状态派生关系，将控制平面和数据平面的行为与状态演化统一建模，实现从异常规则到数据平面内部状态的跨平面溯源，从而为攻击根因调查提供更加完整的运行时依赖证据。
## 3 ProvP4 Goals and Challenges
**Design Goals：**
Goal (G1): Complete Observability.
ProvP4 必须能够提供全面的网络运行视图，覆盖三个方面：

| 可观测对象                    | 具体内容             |
| ------------------------ | ---------------- |
| Data Plane               | 数据包处理、内部状态读写     |
| Control Plane            | 控制事件处理、网络状态更新    |
| Cross-plane Interactions | 控制平面与数据平面之间的信息交互 |
Goal (G2): Analysis Capabilities.
仅仅采集大量运行时事件，并不能直接帮助安全人员完成攻击调查。
ProvP4 还需要提供相应的调查查询能力（Investigative Queries），并满足三个要求：

|要求|含义|
|---|---|
|Minimal Knowledge|调查人员只需要掌握少量关于底层 P4 程序的知识|
|Generic|查询机制不应仅针对某一种攻击|
|Cross-program|能够适用于不同类型的 P4 程序|
 G3：Security（安全性）
如果攻击者能够绕过或者篡改溯源采集机制，那么生成的溯源图就不能作为可信的调查证据。
因此，作者希望 ProvP4 作为一种 **Reference Monitor（引用监控器）** 运行。
**技术挑战**
TC1：No Clear Userspace/Kernelspace Boundary
技术挑战一：缺少明确的用户空间与内核空间边界。
Program Analysis（程序分析）：识别 P4 程序中的内存声明、状态操作及跨平面通信操作。
Program Instrumentation（程序插桩）：在原始 P4 程序中添加溯源记录语句，将运行时信息写入专门的 Provenance Registers，并通过编译过程实施隔离。
(TC2): Reasoning Capabilities.
技术挑战二：面向内部状态的推理与分析能力。
TC2 的核心解决方案是构建能够表达 P4 程序状态语义的溯源模型，并通过活动划分与状态版本化提高依赖关系的精确性。
TC3：Data Plane Event Scaling Capabilities
技术挑战三：数据平面事件的规模与采集开销。
大量数据包可能只是按照现有规则进行正常转发，并没有修改相关持久化状态。以具有诊断价值的状态操作为中心进行选择性溯源采集，而不是进行全量数据包日志记录。利用程序分析识别会影响关键状态变量的代码路径和操作，然后仅在相关位置插入溯源采集代码。

|技术挑战|核心问题|解决方案|
|---|---|---|
|TC1：安全边界缺失|在哪里采集，如何安全采集？|以 P4 程序为共同抽象层，实施隔离式插桩|
|TC2：推理能力不足|如何表达状态演化与依赖关系？|状态感知溯源模型、活动划分、版本化|
|TC3：事件规模过大|应该采集哪些事件，如何降低开销？|程序分析与针对性插桩|
## 4 Provenance Model
We define a provenance model of *relevant objects, states, identifiers, and system principals (or agents)* for programmable data plane operations, inspired by W3C PROV [63] and incorporating programmable network semantics.
**Definitions.**  A *provenance graph* is a directed acyclic graph (DAG) G (V , E), where a node v ∈ V represents an Agent, Entity, or Activity, with the various subtypes listed and described in Table 2. Entities denote network objects, activities represent packet or event processing, and agents control network actions. An edge e ∈ E belongs to one of {Used, WasGeneratedBy, WasDerivedFrom, WasAssociatedWith}, capturing relationships such as read/write, modification, or attribution across data and control plane.

| 节点       | 回答的问题                                                                                                                                           |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Agent    | 谁执行了相关活动？A data or control plane object that incorporates state  (e.g., MATRule, Register, Counter, PacketIn, and PacketOut).                   |
| Activity | 发生了什么处理过程？An abstraction of processing events or packets inside  the control or data plane (e.g., PacketProcessor and EventProcessor).          |
| Entity   | 处理过程中使用或生成了什么对象？A system principal responsible for performing an activity  (e.g., Switch, Switch port, Control plane program, and Application). |
五种典型 Entity。

| Entity 子类型 | 含义             |     |
| ---------- | -------------- | --- |
| MATRule    | 匹配动作表中的具体规则    |     |
| Register   | 数据平面的寄存器状态     |     |
| Counter    | 数据平面的计数器状态     |     |
| PacketIn   | 数据平面发送至控制平面的消息 |     |
| PacketOut  | 控制平面发送至数据平面的消息 |     |
Agent 用于描述活动的执行归属。

|Agent 子类型|含义|
|---|---|
|Switch|执行数据包处理的交换机|
|Switch Port|与相关处理活动关联的交换机端口|
|Control Plane Program|执行控制平面逻辑的程序|
|Application|网络管理或安全应用|
四类边关系总结

| 关系                | 起始节点     | 目标节点     | 对应语义   |
| ----------------- | -------- | -------- | ------ |
| Used              | Activity | Entity   | 读取、使用  |
| WasGeneratedBy    | Entity   | Activity | 写入、生成  |
| WasDerivedFrom    | Entity   | Entity   | 修改、派生  |
| WasAssociatedWith | Activity | Agent    | 执行主体关联 |
**Partitioning and Versioning.**
A P4 program can be viewed as a  long-running process executing multiple actions on incoming packets, causing various state changes.
Dependency Explosion（依赖爆炸）