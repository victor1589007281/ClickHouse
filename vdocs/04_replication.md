# ClickHouse 复制原理详解

## 1. 复制概述

ClickHouse 使用 **ReplicatedMergeTree** 系列引擎实现数据复制，依赖 ZooKeeper（或 ClickHouse Keeper）进行分布式协调。

### 1.1 核心特性

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Features["**复制特性**"]
        F1["**异步多主复制**<br/>任意副本可写入"]
        F2["**最终一致性**<br/>数据最终同步"]
        F3["**自动故障恢复**<br/>副本自动同步"]
        F4["**去重机制**<br/>防止数据重复"]
        F5["**Quorum写入**<br/>可选强一致性"]
    end
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Storages/StorageReplicatedMergeTree.h/cpp` | 复制表主体实现 |
| `src/Storages/MergeTree/ReplicatedMergeTreeQueue.cpp` | 复制队列管理 |
| `src/Storages/MergeTree/ReplicatedMergeTreeLogEntry.cpp` | 日志条目 |
| `src/Storages/MergeTree/DataPartsExchange.cpp` | Part数据交换 |

## 2. 复制架构

### 2.1 整体架构图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph Cluster["**ClickHouse 集群**"]
        subgraph Shard1["**Shard 1**"]
            R1A["**Replica 1A**<br/>192.168.1.1"]
            R1B["**Replica 1B**<br/>192.168.1.2"]
        end
        
        subgraph Shard2["**Shard 2**"]
            R2A["**Replica 2A**<br/>192.168.1.3"]
            R2B["**Replica 2B**<br/>192.168.1.4"]
        end
    end
    
    subgraph ZK["**ZooKeeper / Keeper**"]
        ZK1["**Node 1**"]
        ZK2["**Node 2**"]
        ZK3["**Node 3**"]
    end
    
    R1A <--> ZK
    R1B <--> ZK
    R2A <--> ZK
    R2B <--> ZK
    
    R1A <-.->|"数据同步"| R1B
    R2A <-.->|"数据同步"| R2B
```

### 2.2 ZooKeeper 节点结构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph ZKPath["**ZooKeeper 路径结构**"]
        Root["/clickhouse/tables/01/table_name"]
        
        Root --> Metadata["**/metadata**<br/>表结构信息"]
        Root --> Columns["**/columns**<br/>列定义"]
        Root --> Log["**/log**<br/>操作日志"]
        Root --> Replicas["**/replicas**"]
        Root --> BlockNumbers["**/block_numbers**<br/>块编号"]
        Root --> Blocks["**/blocks**<br/>去重块ID"]
        Root --> Leader["**/leader_election**<br/>Leader选举"]
        Root --> Mutations["**/mutations**<br/>变异操作"]
        Root --> Quorum["**/quorum**<br/>Quorum状态"]
        
        Replicas --> R1["**/replica1**"]
        Replicas --> R2["**/replica2**"]
        
        R1 --> R1Parts["**/parts**<br/>Part列表"]
        R1 --> R1Queue["**/queue**<br/>复制队列"]
        R1 --> R1Active["**/is_active**<br/>活跃状态"]
        R1 --> R1Host["**/host**<br/>主机地址"]
    end
```

## 3. 复制流程

### 3.1 INSERT 复制流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant R1 as **Replica1**
    participant ZK as **ZooKeeper**
    participant R2 as **Replica2**
    
    C->>R1: INSERT INTO table
    R1->>R1: 写入本地Part
    R1->>ZK: 获取block_number
    ZK-->>R1: block_number=123
    R1->>ZK: 注册block_id到/blocks(去重)
    R1->>ZK: 添加log条目GET part_123
    R1->>ZK: 注册part到/replicas/r1/parts
    R1-->>C: INSERT完成
    
    Note over R2: 监听log变化
    R2->>ZK: 拉取新log条目
    ZK-->>R2: GET part_123
    R2->>R2: 添加到本地queue
    R2->>R1: Fetch part_123数据
    R1-->>R2: Part数据
    R2->>R2: 写入本地
    R2->>ZK: 注册part到/replicas/r2/parts
```

### 3.2 复制队列处理

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    subgraph Queue["**复制队列处理**"]
        PullLog["**pullLogsToQueue**<br/>从ZK拉取日志"]
        AddQueue["**添加到本地队列**"]
        ProcessEntry["**processQueueEntry**<br/>处理队列条目"]
        
        subgraph EntryTypes["**条目类型**"]
            GET["**GET**<br/>获取Part"]
            MERGE["**MERGE**<br/>合并Part"]
            MUTATE["**MUTATE**<br/>变异操作"]
            DROP["**DROP_RANGE**<br/>删除范围"]
            ATTACH["**ATTACH**<br/>附加Part"]
        end
    end
    
    PullLog --> AddQueue
    AddQueue --> ProcessEntry
    ProcessEntry --> EntryTypes
```

### 3.3 日志条目结构

```cpp
// src/Storages/MergeTree/ReplicatedMergeTreeLogEntry.h
struct ReplicatedMergeTreeLogEntryData
{
    enum Type
    {
        EMPTY,              /// 空条目
        GET_PART,           /// 获取Part
        ATTACH_PART,        /// 附加Part
        MERGE_PARTS,        /// 合并Parts
        DROP_RANGE,         /// 删除范围
        CLEAR_COLUMN,       /// 清除列
        CLEAR_INDEX,        /// 清除索引
        REPLACE_RANGE,      /// 替换范围
        MUTATE_PART,        /// 变异Part
        ALTER_METADATA,     /// 修改元数据
        SYNC_PINNED_PART_UUIDS,
        CLONE_PART_FROM_SHARD,
        DROP_PART,          /// 删除Part
    };
    
    Type type = EMPTY;
    String source_replica;      // 源副本
    String new_part_name;       // 新Part名称
    Strings source_parts;       // 源Parts列表
    time_t create_time = 0;     // 创建时间
    // ...
};
```

## 4. 去重机制

### 4.1 Block 去重原理

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant R as **Replica**
    participant ZK as **ZooKeeper**
    
    C->>R: INSERT block (hash=abc123)
    R->>ZK: 检查 /blocks/abc123 是否存在
    
    alt Block不存在
        ZK-->>R: 不存在
        R->>ZK: 创建 /blocks/abc123
        R->>R: 写入数据
        R-->>C: 写入成功
    else Block已存在
        ZK-->>R: 已存在
        R-->>C: 跳过写入(已去重)
    end
```

### 4.2 去重配置

```sql
-- 创建带去重的复制表
CREATE TABLE replicated_example
(
    id UInt64,
    data String,
    insert_time DateTime DEFAULT now()
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/example', '{replica}')
ORDER BY id
SETTINGS 
    replicated_deduplication_window = 100,          -- 去重窗口大小
    replicated_deduplication_window_seconds = 604800; -- 去重窗口时间(秒)
```

## 5. 合并协调

### 5.1 Leader 选举

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph LeaderElection["**Leader 选举**"]
        R1["**Replica1**"] -->|"创建临时节点"| LE["**/leader_election/leader-xxx**"]
        R2["**Replica2**"] -->|"创建临时节点"| LE
        R3["**Replica3**"] -->|"创建临时节点"| LE
        
        LE -->|"最小序号"| Leader["**Leader**<br/>负责调度Merge/Mutate"]
    end
    
    Note["注意: 从 ClickHouse 20.5 开始<br/>支持多Leader并发操作"]
```

### 5.2 Merge 协调流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant L as **Leader Replica**
    participant ZK as **ZooKeeper**
    participant R as **Other Replicas**
    
    L->>L: 选择待合并的Parts
    L->>ZK: 检查/block_numbers获取编号
    L->>ZK: 写入MERGE log条目
    L->>L: 执行合并
    L->>ZK: 注册新Part
    
    Note over R: 监听log
    R->>ZK: 拉取MERGE条目
    R->>R: 检查本地是否有源Parts
    
    alt 有源Parts
        R->>R: 本地执行合并
    else 没有源Parts
        R->>L: Fetch合并后的Part
        L-->>R: Part数据
    end
    R->>ZK: 注册新Part
```

## 6. Quorum 写入

### 6.1 Quorum 模式

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph QuorumWrite["**Quorum 写入**"]
        Insert["**INSERT**"] --> Wait["等待N个副本确认"]
        Wait --> Success["写入成功"]
        
        subgraph Replicas["**副本状态**"]
            R1["✓ Replica1 已写入"]
            R2["✓ Replica2 已写入"]
            R3["... Replica3 写入中"]
        end
    end
    
    Note["Quorum = insert_quorum 设置<br/>默认=0 表示不等待"]
```

### 6.2 Quorum 配置

```sql
-- 设置 Quorum 写入
SET insert_quorum = 2;           -- 需要2个副本确认
SET insert_quorum_timeout = 60000; -- 超时60秒
SET insert_quorum_parallel = 1;  -- 并行quorum写入

-- 或在表级别设置
CREATE TABLE quorum_example (...)
ENGINE = ReplicatedMergeTree(...)
SETTINGS 
    insert_quorum = 2,
    insert_quorum_parallel = 1;
```

### 6.3 Quorum 读取

```sql
-- 启用 Quorum 读取，确保读取最新数据
SET select_sequential_consistency = 1;
SELECT * FROM quorum_example WHERE ...;
```

## 7. 数据同步

### 7.1 Part Fetch 流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant R1 as **Replica1(需要Part)**
    participant ZK as **ZooKeeper**
    participant R2 as **Replica2(有Part)**
    
    R1->>ZK: 查询哪个副本有Part
    ZK-->>R1: Replica2有此Part
    R1->>R2: HTTP请求 /replicated_part
    R2->>R2: 读取Part数据
    R2-->>R1: 流式传输Part数据
    R1->>R1: 验证校验和
    R1->>R1: 写入本地存储
    R1->>ZK: 注册Part
```

### 7.2 DataPartsExchange 实现

```cpp
// src/Storages/MergeTree/DataPartsExchange.cpp

class Fetcher
{
public:
    MutableDataPartPtr fetchSelectedPart(
        const StorageMetadataPtr & metadata_snapshot,
        ContextPtr context,
        const String & part_name,
        const String & replica_path,
        const String & host,
        int port,
        const ConnectionTimeouts & timeouts,
        bool to_detached = false,
        const String & interserver_scheme = ""
    );
    
private:
    // 通过 HTTP 获取 Part 数据
    // 支持压缩传输、断点续传等
};

class Service
{
public:
    // 响应其他副本的 Fetch 请求
    void processQuery(const HTMLForm & params, ReadBuffer & body, WriteBuffer & out);
};
```

## 8. 故障恢复

### 8.1 副本恢复流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    Start["**副本启动**"] --> CheckZK["检查ZK连接"]
    CheckZK --> CheckParts["检查本地Parts"]
    CheckParts --> Compare["与ZK记录对比"]
    
    Compare --> Missing{"有缺失Part?"}
    Missing -->|"是"| Queue["加入Fetch队列"]
    Missing -->|"否"| Extra{"有多余Part?"}
    
    Extra -->|"是"| Remove["移除多余Part"]
    Extra -->|"否"| Sync["同步完成"]
    
    Queue --> Fetch["从其他副本Fetch"]
    Fetch --> Sync
    Remove --> Sync
    
    Sync --> ProcessQueue["处理复制队列"]
    ProcessQueue --> Ready["**副本就绪**"]
```

### 8.2 SYSTEM 命令

```sql
-- 同步副本
SYSTEM SYNC REPLICA table_name;

-- 重启复制队列
SYSTEM RESTART REPLICA table_name;

-- 恢复副本
SYSTEM RESTORE REPLICA table_name;

-- 删除副本（从ZK中移除）
SYSTEM DROP REPLICA 'replica_name' FROM table_name;

-- 等待复制队列处理完毕
SYSTEM SYNC REPLICA table_name STRICT;
```

## 9. 监控与诊断

### 9.1 系统表

| 表名 | 说明 |
|------|------|
| `system.replicas` | 副本状态信息 |
| `system.replication_queue` | 复制队列 |
| `system.replicated_fetches` | 正在进行的Fetch |
| `system.replicated_merge_tree_settings` | 复制表设置 |

### 9.2 查询示例

```sql
-- 查看副本状态
SELECT 
    database,
    table,
    is_leader,
    is_readonly,
    queue_size,
    inserts_in_queue,
    merges_in_queue,
    log_max_index,
    log_pointer,
    total_replicas,
    active_replicas
FROM system.replicas
WHERE table = 'my_table';

-- 查看复制队列
SELECT 
    type,
    new_part_name,
    source_replica,
    create_time,
    num_tries,
    last_exception
FROM system.replication_queue
WHERE table = 'my_table';

-- 查看Fetch状态
SELECT 
    database,
    table,
    result_part_name,
    source_replica_hostname,
    elapsed,
    progress
FROM system.replicated_fetches;
```

## 10. 复制表配置

### 10.1 创建复制表

```sql
CREATE TABLE replicated_table
(
    id UInt64,
    data String,
    timestamp DateTime
)
ENGINE = ReplicatedMergeTree(
    '/clickhouse/tables/{shard}/replicated_table',  -- ZK路径
    '{replica}'                                      -- 副本名称
)
PARTITION BY toYYYYMM(timestamp)
ORDER BY (id, timestamp);
```

### 10.2 宏变量配置

```xml
<!-- config.xml 或 config.d/macros.xml -->
<macros>
    <shard>01</shard>
    <replica>replica1</replica>
    <cluster>my_cluster</cluster>
</macros>
```

### 10.3 重要设置

| 设置 | 说明 | 默认值 |
|------|------|--------|
| `replicated_deduplication_window` | 去重窗口条目数 | 1000 |
| `replicated_deduplication_window_seconds` | 去重窗口时间 | 604800 |
| `max_replicated_fetches_network_bandwidth` | Fetch带宽限制 | 0(无限) |
| `max_replicated_sends_network_bandwidth` | Send带宽限制 | 0(无限) |
| `always_fetch_merged_part` | 总是Fetch合并后Part | 0 |

## 11. 零拷贝复制（Zero-Copy Replication）

### 11.1 概念

对于 S3 等对象存储，支持零拷贝复制，避免重复传输数据。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph ZeroCopy["**零拷贝复制**"]
        R1["**Replica1**"] --> S3["**S3 存储**"]
        R2["**Replica2**"] --> S3
        R3["**Replica3**"] --> S3
        
        Note["所有副本共享同一份S3数据<br/>只复制元数据"]
    end
```

### 11.2 配置

```xml
<storage_configuration>
    <disks>
        <s3>
            <type>s3</type>
            <endpoint>...</endpoint>
        </s3>
    </disks>
    <policies>
        <s3_main>
            <volumes>
                <main>
                    <disk>s3</disk>
                </main>
            </volumes>
        </s3_main>
    </policies>
</storage_configuration>
```

```sql
CREATE TABLE zero_copy_table (...)
ENGINE = ReplicatedMergeTree(...)
SETTINGS 
    storage_policy = 's3_main',
    allow_remote_fs_zero_copy_replication = 1;
```

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [06_ha.md](06_ha.md) - 高可用方案
- [07_network.md](07_network.md) - 网络模型


