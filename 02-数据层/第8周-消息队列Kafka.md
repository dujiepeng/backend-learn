# 第 8 周：消息队列 Kafka（深度版）

> 对应学习计划第 8 周。
> 学习目标：理解 MQ 的三大价值，搞懂 Kafka 的分区模型与高吞吐设计，逐环节解决"不丢、不重、有序"三大可靠性问题，完成"下单→异步扣库存"实战。
> 节奏：Day 1 为什么需要 MQ，Day 2 Kafka 架构模型，Day 3 高吞吐的秘密，Day 4 不丢消息，Day 5 不重与有序，Day 6 实战，Day 7 复盘+数据层里程碑。

---

## 一、为什么需要消息队列

### 1.1 三大价值（每个都要能举出业务例子）

**① 异步化**：下单流程原来要同步走"创建订单→扣库存→发券→发短信→通知仓库"，链路越长越慢越脆弱。核心链路只留"创建订单+扣库存"，其余发消息异步做 —— 响应时间从 800ms 降到 100ms。

**② 削峰填谷**：秒杀 1 秒 10 万请求直接打到 DB = 雪崩。请求先堆进 MQ，后端按自己的能力（如 2000/s）匀速消费 —— **用延迟换生存**。

**③ 解耦**：订单系统不再直接调用库存/通知/积分系统，只发"订单已创建"事件。新增一个"风控系统"要订阅订单？不用改订单系统一行代码。

### 1.2 代价（辩证看 MQ）

引入 MQ 不是免费的：系统可用性依赖变多（MQ 挂了整条链路受影响）、**一致性问题复杂化**（第 10 周分布式事务的源头）、消息堆积要治理。原则：**同步能满足就别上 MQ。**

### 1.3 主流 MQ 速览

| | RabbitMQ | RocketMQ | Kafka |
|---|---|---|---|
| 吞吐 | 万级 | 十万级 | **百万级** |
| 延迟 | 微秒级（最低） | 毫秒级 | 毫秒级 |
| 特色 | 灵活路由、AMQP 标准 | 事务消息、延迟消息（阿里系） | 大数据生态、日志/流处理 |
| 适合 | 业务消息、中小规模 | 电商业务消息 | 海量数据管道 |

本课以 Kafka 为主线（模型最具教学价值），概念基本可迁移。

---

## 二、Kafka 架构模型

### 2.1 核心概念地图

```
Producer ──► Broker（Kafka 服务器节点）◄── Consumer（属于某个 Consumer Group）
                │
                └── Topic（逻辑主题，如 "order-events"）
                     ├── Partition 0  ──► 有序的不可变消息日志文件
                     ├── Partition 1      [msg0][msg1][msg2]...
                     └── Partition 2         ▲ 每条消息有 offset（位移）

每条消息 = key + value + offset
消息投到哪个 partition：按 key 哈希（同 key 必同分区）或轮询
```

**分区是 Kafka 一切设计的关键**：

- **水平扩展**：一个 Topic 的数据和负载摊到多个分区、多个 Broker
- **并行度**：一个分区同一时刻只能被**消费组内一个消费者**消费 → 消费并行度上限 = 分区数（分区 8 个，消费者起 16 个，8 个干瞪眼）
- **顺序性**：顺序只在**分区内**保证（所以"订单维度有序"要按订单 ID 做 key）

### 2.2 副本与高可用

```
Partition 0：Leader 副本（Broker 1）← 所有读写都走 Leader
            Follower 副本（Broker 2、3）← 只同步，不服务

ISR（In-Sync Replicas）：跟得上 Leader 的副本集合
Leader 挂了 → 从 ISR 里选新 Leader（ZK/KRaft 协调）→ 服务继续
acks=all + min.insync.replicas=2 = "至少两份才算写成功"
```

### 2.3 消费组与 Rebalance

同组消费者瓜分分区（组内互斥），不同组各自全量消费（发布订阅模式由此实现）。组成员变化/分区变化触发 **Rebalance**：重新分配分区，期间全组暂停消费 —— 频繁 Rebalance 是生产常见问题（消费超时、心跳超时导致），要监控。

---

## 三、Kafka 高吞吐的四个工程秘密

为什么 Kafka 单机每秒能扛几十万条消息？（全是第 1-3 周知识的应用）

1. **顺序写磁盘**：消息追加到日志文件末尾。机械盘顺序写可达数百 MB/s，接近内存随机写 —— "磁盘慢"的刻板印象只适用于随机 IO
2. **Page Cache 当缓冲**：不自己搞进程内缓存，直接读写 OS 页缓存（写先进内存，异步刷盘；读大概率命中内存）
3. **零拷贝（sendfile）**：消费时数据从 Page Cache 直接进网卡，不经过用户态 —— 第 1 周零拷贝的工业级应用
4. **批量 + 压缩**：Producer 攒批发送（`batch.size`/`linger.ms`）、端到端压缩 —— 网络利用率最大化

**设计启示：Kafka 没有发明新技术，而是把 OS 的既有能力（顺序写、页缓存、sendfile）用到极致。**

---

## 四、不丢消息：全链路逐环节防守

消息旅程：`Producer → Broker → Consumer`，每一环都可能丢。

### 4.1 生产端

```
❌ 错误姿势：send() 后不管结果（fire-and-forget）
✅ 正确姿势：
   acks=all（等 ISR 全部写入才算成功）
   retries=Integer.MAX_VALUE（网络抖动自动重试）
   异步发送必须处理 callback 里的异常 → 失败落本地表/告警
```

### 4.2 Broker 端

```
acks=all 只是请求侧要求，Broker 侧要配套：
  replication.factor=3
  min.insync.replicas=2     ← 关键！否则 Leader 单机写入就算成功，
                              Leader 宕机且副本没同步 → 丢数据
  unclean.leader.election.enable=false  ← 禁止从"落后副本"里选 Leader
```

### 4.3 消费端（最易犯错）

```
❌ 错误：enable.auto.commit=true + 拿到消息先提交 offset 再处理
        → 处理到一半宕机 → offset 已提交 → 这条消息永远丢了
✅ 正确：先处理完（落库/调接口成功）→ 再手动 commit offset
        → 宕机最坏情况：重复消费（下一节解决）
```

**记住这个核心权衡：at-most-once（先提交后处理，可能丢）vs at-least-once（先处理后提交，可能重）。业务几乎都选 at-least-once + 幂等。**

---

## 五、不重复与有序

### 5.1 幂等消费：业务的正确姿势

"exactly-once" 很难且贵，工程标准解是 **at-least-once + 消费幂等**：

```
幂等三板斧（按场景选）：
① 数据库唯一键：消息带业务唯一 ID（如订单号），消费时 INSERT 幂等表，
  主键冲突 = 处理过了 → 直接跳过
② 状态机校验：UPDATE ... SET status=2 WHERE id=? AND status=1
  （乐观状态流转，重复执行无害）
③ Redis SETNX：处理前 SETNX msg_id，已存在则跳过
```

Kafka 也提供**幂等 Producer**（`enable.idempotence=true`，解决单分区重复发送）和**事务**（跨分区原子写 + 消费端 read_committed）—— 了解能力边界即可，业务幂等依然要自己保证（重启、Rebalance 后的重复不在其防护范围）。

### 5.2 顺序性

- 全局有序：只能 1 个分区（牺牲并行度）
- **局部有序（实战标准答案）**：按业务 key 分区 —— 订单消息按 `order_id` 哈希，同一订单的事件永远进同一分区、被同一消费者按序消费
- 消费端：多线程处理时注意不能把同 key 消息打散到不同线程

### 5.3 消息堆积治理

现象：消费速度 < 生产速度，lag（滞后量）持续增长。排查与治理：

```
1. 看监控：lag 指标 + 消费耗时
2. 消费者太慢 → 优化处理逻辑（批量、异步、SQL 优化）
3. 并行度不够 → 加消费者（但不能超过分区数）→ 不够就加分区
4. 紧急止血：临时把消息转发到更多分区的新 topic，加消费者集群消化
```

---

## 六、周六实战：下单异步链路（Day 6）

```bash
# 本地起 Kafka（推荐 docker-compose，docker 用法第 13 周详讲）
docker run -d --name kafka -p 9092:9092 \
  -e KAFKA_CFG_NODE_ID=0 \
  -e KAFKA_CFG_PROCESS_ROLES=controller,broker \
  -e KAFKA_CFG_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
  -e KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_CFG_CONTROLLER_QUORUM_VOTERS=0@localhost:9093 \
  bitnami/kafka:latest
```

实战任务（用你主攻语言的 Kafka 客户端）：

```
任务 1：创建 topic "order-events"，3 个分区
任务 2：Producer —— 模拟下单，消息体 {orderId, skuId, count}，key=orderId
任务 3：Consumer —— "库存服务"消费消息扣减 MySQL 库存（UPDATE ... SET stock=stock-?
        WHERE sku_id=? AND stock>=?），成功后手动提交 offset
任务 4：幂等验证 —— 在消费端手动让同一条消息处理两次（重启消费者、
        不提交 offset），观察库存是否被重复扣减 → 用唯一键幂等表修复
任务 5：顺序性验证 —— 同一 orderId 连发 create/pay/cancel 三条消息，
        观察消费顺序；再换不同 orderId 观察并行效果
任务 6（选做）：压测 Producer 吞吐，调整 batch.size / linger.ms 对比
```

---

## 七、自测题与参考答案

**1. MQ 的三大价值与代价？**
答：异步化（核心链路变短变快）、削峰（流量整形，用延迟换生存）、解耦（发布订阅，上下游互不知晓）。代价：系统复杂度↑、可用性依赖↑、一致性难题（本地消息表/事务消息来补）、堆积要治理。原则：同步够用就别上。

**2. 怎么保证消息不丢？**
答：三段防守。生产端：acks=all + 重试 + 失败回调落盘。Broker：副本≥3 + min.insync.replicas=2 + 禁止 unclean 选举。消费端：处理成功后再手动提交 offset（at-least-once）。

**3. 怎么解决重复消费？**
答：接受 at-least-once 的语义，业务侧做幂等：唯一键去重表 / 状态机条件更新 / Redis SETNX。Kafka 幂等 Producer 只防"生产端重试重复"，防不了消费端。

**4. Kafka 为什么快？**
答：顺序写盘 + Page Cache + sendfile 零拷贝 + 批量压缩。本质：把 OS 能力用到极致而非重造轮子。

**5. 如何保证订单消息的时序？**
答：分区内有序 + 按 orderId 做分区 key → 同订单消息进同分区被同消费者顺序消费。全局有序只有单分区，牺牲并行度，几乎不用。

**6. 消费组里消费者比分区多会怎样？Rebalance 是什么？**
答：多余消费者闲置 —— 消费并行度上限=分区数。Rebalance 是分区在消费者间的重新分配，期间全组停消费；由成员增减/订阅变化触发，频繁发生要排查消费超时和心跳配置。

---

## 扩展阅读

1. 《Kafka 权威指南》（Neha Narkhede，作者即 Kafka 作者之一）
2. Kafka 官方文档 Design 章节（讲设计哲学最好的一章）
3. RocketMQ 事务消息文档（第 10 周本地消息表的对照方案）

## 数据层里程碑

写《数据层复盘》，用一句话串起 MySQL/Redis/MQ：**"MySQL 管可靠存储，Redis 管快，MQ 管异步与解耦 —— 三者的组合覆盖了 90% 的业务数据流。"**
