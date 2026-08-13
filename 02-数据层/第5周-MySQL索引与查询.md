# 第 5 周：MySQL（上）—— 索引与查询优化（深度版）

> 对应学习计划第 5 周。
> 学习目标：理解 InnoDB 索引的物理结构，能用 explain 读懂任何一条 SQL 的执行路径，建立"索引设计"的肌肉记忆。本周知识密度极高，是后端面试和日常开发的重灾区。
> 节奏：Day 1 InnoDB 存储结构，Day 2 索引体系，Day 3 索引失效与优化法则，Day 4 explain 精读，Day 5 慢查询与深分页，Day 6 百万数据索引实验，Day 7 复盘。

---

## 一、InnoDB 的存储世界观

### 1.1 页：一切的基本单位

InnoDB 按**页（Page，默认 16KB）** 管理数据，磁盘读写的最小单位就是页 —— 即使只要 1 行，也读整个页。这是第 1、3 周知识的直接应用：操作系统的页缓存、B+ 树的"节点 = 页"，在这里合流。

```
页内部（简化）：[页头 | 行记录链表 | 空闲空间 | Page Directory（槽位） | 页尾]
页之间：B+ 树组织
行内：trx_id（事务id）+ roll_pointer（回滚指针）—— 第 6 周 MVCC 的关键
```

### 1.2 Buffer Pool：为什么不直接用 OS 的页缓存

InnoDB 自己管一块内存（通常配物理内存的 50-70%）缓存数据页和索引页。第 1 周埋的伏笔现在揭晓：

- OS 页缓存的置换策略不懂数据库访问模式（LRU 怕全表扫描）
- InnoDB 的 LRU 分 **young（5/8）/old（3/8）** 两段：新读入的页放 old 头部，停留超过 `innodb_old_blocks_time`（默认 1s）且再次被访问才晋升 young —— 全表扫描的页永远进不了核心区，热页得到保护
- Buffer Pool 还能做写缓冲（change buffer）、预读（read ahead）等 OS 不懂的优化

**修改数据的完整路径**（把 redo log 也带上，第 6 周深化）：

```
UPDATE 一行：
1. 从 Buffer Pool 找这页（不在则从磁盘读入）
2. 改内存中的页（此时是"脏页"）
3. 写 redo log（WAL：先写日志再落盘，崩溃恢复靠它）
4. 事务提交
5. 脏页由后台线程慢慢刷回磁盘 —— 写入的"内存加速"全靠这个异步
```

---

## 二、索引体系：聚簇与二级

### 2.1 聚簇索引（Clustered Index）

**数据本身就在索引的叶子节点上**，一张表只有一个（就是主键索引）：

```
主键 id 的 B+ 树：
        [ 10 | 50 ]                  ← 非叶子：只有主键值 + 页指针
       /    |     \
  [1..9 完整行][10..49 完整行][50.. 完整行]   ← 叶子：整行数据
```

推论：
- **主键查询 = 一次索引查找直接拿到整行**，最快
- 没有主键？InnoDB 找第一个非空唯一索引顶上；还没有就生成隐藏的 6 字节 row_id
- **主键要短小有序**：因为所有二级索引都存主键值（见下），主键越大所有索引越胖；随机主键（UUID）导致插入时页分裂、数据离散 —— 所以互联网规范强制"自增 bigint 主键"

### 2.2 二级索引与回表

```
name 字段的二级索引：
        [ 'li' | 'wang' ]
       /       |        \
  [li→id=5][wang→id=8]...      ← 叶子只存 (name, 主键id)，不存整行

SELECT * WHERE name='li' 的过程：
1. 走 name 索引找到 id=5
2. 拿 id=5 再去聚簇索引查整行 ← 这一步叫"回表"，多走一棵 B+ 树
```

### 2.3 覆盖索引：消灭回表

```sql
-- 索引是 (name, age)
SELECT name, age FROM user WHERE name = 'li';
-- 要查的列都在索引里 → 不用回表，explain 的 Extra 显示 "Using index"
```

**优化套路**：高频查询把"查询条件列 + 返回列"做成联合索引，用覆盖索引消灭回表。代价：索引变宽、写入变慢 —— 权衡。

### 2.4 联合索引与最左前缀

联合索引 `(a, b, c)` 的排序规则：**先按 a 排，a 相同按 b 排，再按 c**。于是：

```
能用上索引：WHERE a=?  /  a=? AND b=?  /  a=? AND b=? AND c=?
            a=? AND b=? ORDER BY c
用不上/部分用：WHERE b=?（跳过 a，索引无序无法利用）
              WHERE a>? AND b=?（a 范围查询后，b 在索引内无序，
                                只能用到 a 这一段 —— "范围之后失效"）
```

记忆法：联合索引像电话簿 —— 按"姓,名"排序，你可以查"姓张的"、查"姓张名三X的"，但没法高效查"名叫三X的"。

### 2.5 索引下推（ICP，5.6+）

```sql
-- 索引 (name, age)，查询：
WHERE name LIKE '张%' AND age = 20
-- 没有 ICP：按 name 找到所有"张X"，逐个回表再过滤 age
-- 有 ICP：在索引里就顺手过滤 age=20，只回表满足条件的行
-- explain 的 Extra: "Using index condition"
```

---

## 三、索引失效的七种死法（背表不如懂原理）

原理一句话：**任何破坏"索引里存的是原始值的有序排列"的写法都会失效**。

| 写法 | 为什么失效 |
|------|-----------|
| `WHERE YEAR(create_time)=2024` | 对列用函数 → 索引存的是原始值，函数结果无序 |
| `WHERE age + 1 = 20` | 列参与计算，同理 |
| `WHERE name LIKE '%张'` | 前导通配 → 无法利用排序（`张%` 可以） |
| 隐式类型转换 `WHERE phone = 138...`（phone 是 varchar） | 等价于对列做函数转换 |
| `WHERE a=1 OR b=2`（b 无索引） | OR 一侧无索引则全表扫 |
| 联合索引跳过最左列 | 见电话簿模型 |
| 优化器算出来"还不如全表扫"（数据分布倾斜/要回表太多） | 不是失效，是优化器的成本决策 |

---

## 四、explain：读懂优化器的计划

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 5 AND status = 1 ORDER BY create_time DESC LIMIT 10;
```

逐列精读（按重要性排序）：

| 列 | 看什么 | 坏信号 |
|---|---|---|
| **type** | 访问类型，好→坏：const > eq_ref > ref > range > index > **ALL（全表扫，红色警报）** | ALL |
| **key** | 实际用了哪个索引 | NULL（没用索引） |
| **rows** | 预估扫描行数 | 与返回行数差几个数量级 |
| **Extra** | 附加信息 | `Using filesort`（额外排序）、`Using temporary`（临时表）；好信号：`Using index`（覆盖索引） |
| key_len | 用了索引的前多少字节 | 判断联合索引用到第几列 |

**一个完整分析案例**：

```sql
-- 表 orders(user_id, status, create_time)，100 万行
-- 查询：某用户最近的 10 个已支付订单
SELECT * FROM orders WHERE user_id=5 AND status=1
ORDER BY create_time DESC LIMIT 10;

-- 索引设计：KEY idx_user_status_time (user_id, status, create_time)
-- 执行路径：索引定位 user_id=5 且 status=1 的区间（B+树 log n 次IO）
--   → 该区间在索引内恰好按 create_time 有序 → 直接取前 10 个
--   → 回表 10 次拿整行
-- type=ref, rows≈几百（该用户的订单数）, Extra=Using where
-- 没有 filesort（排序被索引天然解决了）—— 这就是"好索引"的标准
```

---

## 五、慢查询与深分页

### 5.1 慢查询治理流程

```
1. 开慢查询日志：slow_query_log=1, long_query_time=1（秒）
2. 用 mysqldumpslow 或 pt-query-digest 聚合分析，找出 TOP 慢 SQL
3. explain 分析 → 加索引/改写 SQL/覆盖索引
4. 上线后验证 slow log 里该 SQL 消失
```

### 5.2 深分页问题（生产经典坑）

```sql
SELECT * FROM orders ORDER BY id LIMIT 1000000, 10;
-- 问题：要先把前 1000010 行全部读出来排序，再扔掉前 100 万行
-- 深度越深越慢，本质：offset 部分全是白费功
```

解法：

```sql
-- ① 游标/延迟关联：记录上次最大 id
SELECT * FROM orders WHERE id > 1000000 ORDER BY id LIMIT 10;

-- ② 子查询先拿主键（走索引不回表），再回表取行
SELECT o.* FROM orders o
JOIN (SELECT id FROM orders ORDER BY id LIMIT 1000000, 10) t ON o.id = t.id;

-- ③ 业务上禁止深分页（"加载更多"代替页码跳转到第 10000 页）—— 最常见
```

---

## 六、周六实验：百万数据索引对比（Day 6，本周核心产出）

```sql
-- 1. 建表造 100 万数据（用存储过程或脚本批量插入）
CREATE TABLE users (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  name VARCHAR(32), age INT, city VARCHAR(32),
  email VARCHAR(64), created_at DATETIME,
  KEY idx_name (name),
  KEY idx_city_age (city, age)
);

-- 2. 对比实验（每条 SQL 记录：执行时间 + explain 输出）
--    A. 主键查询 vs 无索引列查询
--    B. 单列索引 vs 联合索引（最左前缀命中/不命中）
--    C. 覆盖索引 vs 回表（同查询，一次 SELECT 索引列，一次 SELECT *）
--    D. 索引失效：对 name 用函数、LIKE '%x'
--    E. 深分页：LIMIT 100,10 vs LIMIT 500000,10 vs 游标写法
-- 3. 把 5 组结果整理成表格写入笔记
```

**预期收获**：亲眼看"有无索引从 800ms 到 0.5ms"的差距；亲眼看深分页随深度线性变慢而游标恒定。

---

## 七、自测题与参考答案

**1. 为什么主键要选自增 bigint 而不是 UUID？**
答：① UUID 长（36 字符 vs 8 字节），所有二级索引叶子都存主键值，主键胖则全部索引胖；② UUID 随机 → 插入位置随机 → 页分裂 + 数据离散 + 缓存命中率低；自增主键永远追加在末尾，顺序写。

**2. 什么是回表？怎么避免？**
答：二级索引叶子只存"索引列+主键"，查整行要拿主键再去聚簇索引查一次。避免：覆盖索引（把返回列做进联合索引）。

**3. 最左前缀原则的本质？**
答：联合索引 (a,b,c) 的物理排序是先 a 后 b 后 c；跳过 a 则 b 在全局无序无法二分查找。范围查询（>、LIKE '%x'）后面的列同理失效，因为范围之后的索引区间内部不再有序。

**4. explain 里你最关心哪几个字段？看到什么会警觉？**
答：type（ALL=全表扫警报）、key（是否用上预期索引）、rows（扫描行数量级）、Extra（filesort/temporary 是优化目标，Using index 是好信号）。

**5. 为什么深分页越来越慢？三种解法？**
答：offset 前的行全部白读白排序。解法：游标（id > last_id）、延迟关联（子查询先取主键再回表）、产品上禁深分页。

**6. Buffer Pool 为什么分 young/old？（呼应第 1、3 周）**
答：防全表扫描等一次性访问把热页挤出 —— 新页进 old 区，停留超阈值且被再次访问才晋升 young 区。LRU 的"顺序扫描污染"问题的工程解。

---

## 扩展阅读

1. 《MySQL 是怎样运行的》（本周主力教材，第 4-7 章）
2. 官方文档 InnoDB Row Formats / Buffer Pool 章节
3. 极客时间《MySQL 实战 45 讲》索引篇
