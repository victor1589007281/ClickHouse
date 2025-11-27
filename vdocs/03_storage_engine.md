# ClickHouse MergeTree 存储引擎详解

## 1. MergeTree 概述

MergeTree 是 ClickHouse 最核心、最强大的存储引擎，适用于高负载的数据插入和分析查询场景。

### 1.1 核心特性

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Features["**MergeTree 核心特性**"]
        F1["**数据分区**<br/>按分区键组织数据"]
        F2["**主键排序**<br/>数据按主键有序存储"]
        F3["**稀疏索引**<br/>高效的主键索引"]
        F4["**数据压缩**<br/>多种压缩算法"]
        F5["**后台合并**<br/>自动合并数据片段"]
        F6["**TTL支持**<br/>数据自动过期"]
        F7["**采样支持**<br/>近似查询"]
        F8["**跳数索引**<br/>二级索引加速"]
    end
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Storages/StorageMergeTree.h/cpp` | MergeTree 存储实现 |
| `src/Storages/MergeTree/MergeTreeData.h/cpp` | 数据管理核心 |
| `src/Storages/MergeTree/IMergeTreeDataPart.h/cpp` | 数据分片接口 |
| `src/Storages/MergeTree/MergeTreeDataWriter.cpp` | 数据写入 |
| `src/Storages/MergeTree/MergeTreeDataMergerMutator.cpp` | 合并与变异 |

## 2. 数据组织结构

### 2.1 整体架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph Table["**MergeTree 表**"]
        subgraph P1["**Partition: 202401**"]
            Part1["**Part: all_1_1_0**"]
            Part2["**Part: all_2_2_0**"]
            Part3["**Part: all_1_2_1**<br/>merged"]
        end
        
        subgraph P2["**Partition: 202402**"]
            Part4["**Part: all_3_3_0**"]
            Part5["**Part: all_4_4_0**"]
        end
        
        subgraph P3["**Partition: 202403**"]
            Part6["**Part: all_5_5_0**"]
        end
    end
    
    Part1 -.->|"merge"| Part3
    Part2 -.->|"merge"| Part3
```

### 2.2 Part 文件结构

每个 Part（数据分片）是一个目录，包含以下文件：

```
all_1_1_0/                      # Part 目录
├── checksums.txt               # 校验和文件
├── columns.txt                 # 列定义
├── count.txt                   # 行数
├── partition.dat               # 分区值
├── primary.idx                 # 主键索引
├── default_compression_codec.txt
├── [column].bin                # 列数据（压缩）
├── [column].mrk2               # 标记文件（Mark）
├── [column].cmrk2              # 压缩标记
├── minmax_[column].idx         # MinMax 索引
└── skp_idx_[name].idx          # 跳数索引
```

### 2.3 数据文件详解

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Files["**Part 文件组成**"]
        subgraph Data["**数据文件 .bin**"]
            D1["Block 1<br/>压缩数据"]
            D2["Block 2<br/>压缩数据"]
            D3["Block 3<br/>压缩数据"]
        end
        
        subgraph Mark["**标记文件 .mrk2**"]
            M1["Mark 1<br/>offset, granule"]
            M2["Mark 2<br/>offset, granule"]
            M3["Mark 3<br/>offset, granule"]
        end
        
        subgraph Index["**主键索引 primary.idx**"]
            I1["Key 1"]
            I2["Key 8192"]
            I3["Key 16384"]
        end
    end
    
    I1 --> M1
    I2 --> M2
    I3 --> M3
    
    M1 --> D1
    M2 --> D2
    M3 --> D3
```

## 3. 主键与索引

### 3.1 稀疏索引原理

MergeTree 使用**稀疏索引**（Sparse Index），不是为每一行建立索引，而是每隔 `index_granularity` 行（默认 8192）记录一个索引条目。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph SparseIndex["**稀疏索引结构**"]
        direction TB
        subgraph Idx["**primary.idx**"]
            I0["**Granule 0**<br/>key: 2024-01-01"]
            I1["**Granule 1**<br/>key: 2024-01-15"]
            I2["**Granule 2**<br/>key: 2024-02-01"]
            I3["**Granule 3**<br/>key: 2024-02-15"]
        end
        
        subgraph Data["**数据行**"]
            R0["Row 0-8191"]
            R1["Row 8192-16383"]
            R2["Row 16384-24575"]
            R3["Row 24576-32767"]
        end
    end
    
    I0 --> R0
    I1 --> R1
    I2 --> R2
    I3 --> R3
```

### 3.2 查询优化流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant Q as **Query**
    participant PP as **PartitionPruner**
    participant KC as **KeyCondition**
    participant MR as **MarkRanges**
    participant DR as **DataReader**
    
    Q->>PP: WHERE date = '2024-01-15'
    PP->>PP: 分区裁剪
    PP->>KC: 过滤后的分区
    KC->>KC: 主键条件分析
    KC->>MR: 确定Mark范围
    MR->>DR: 读取指定Granule
    DR-->>Q: 返回数据
```

### 3.3 KeyCondition 实现

```cpp
// src/Storages/MergeTree/KeyCondition.cpp
// KeyCondition 用于分析 WHERE 条件与主键的关系

bool KeyCondition::checkInRange(
    size_t used_key_size,
    const FieldRef * left_key,
    const FieldRef * right_key,
    const DataTypes & data_types,
    BoolMask initial_mask) const
{
    // 检查给定的键范围是否可能包含满足条件的数据
    // 返回 true 表示可能有数据，需要继续读取
    // 返回 false 表示可以跳过这个范围
}
```

## 4. 跳数索引（Skip Index）

### 4.1 索引类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph SkipIndex["**跳数索引类型**"]
        MinMax["**minmax**<br/>记录最小/最大值"]
        Set["**set**<br/>记录唯一值集合"]
        BloomFilter["**bloom_filter**<br/>布隆过滤器"]
        Ngram["**ngrambf_v1**<br/>N-gram布隆过滤器"]
        TokenBF["**tokenbf_v1**<br/>分词布隆过滤器"]
    end
    
    MinMax --> |"适用于"| Range["范围查询"]
    Set --> |"适用于"| Equality["等值查询"]
    BloomFilter --> |"适用于"| Membership["存在性检查"]
    Ngram --> |"适用于"| Substring["子串搜索"]
    TokenBF --> |"适用于"| FullText["全文搜索"]
```

### 4.2 创建示例

```sql
CREATE TABLE example_table
(
    id UInt64,
    name String,
    value Float64,
    created_date Date,
    INDEX idx_name name TYPE set(100) GRANULARITY 4,
    INDEX idx_value value TYPE minmax GRANULARITY 4,
    INDEX idx_search name TYPE ngrambf_v1(3, 256, 2, 0) GRANULARITY 4
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(created_date)
ORDER BY (created_date, id);
```

## 5. 数据写入流程

### 5.1 INSERT 流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant W as **MergeTreeDataWriter**
    participant P as **Part Builder**
    participant D as **Disk**
    participant M as **Memory**
    
    C->>W: INSERT 数据块
    W->>W: 按分区键分组
    W->>W: 按主键排序
    W->>P: 创建临时Part
    P->>D: 写入列数据(.bin)
    P->>D: 写入标记文件(.mrk2)
    P->>D: 写入主键索引
    P->>D: 写入校验和
    P->>P: 重命名为正式Part
    P->>M: 添加到活跃Part集合
    M-->>C: 写入成功
```

### 5.2 核心写入代码

```cpp
// src/Storages/MergeTree/MergeTreeDataWriter.cpp

MergeTreeDataWriter::TemporaryPart MergeTreeDataWriter::writeTempPart(
    BlockWithPartition & block_with_partition,
    const StorageMetadataPtr & metadata_snapshot,
    ContextPtr context)
{
    // 1. 按主键排序
    Block block = squashBlockIntoOne(std::move(block_with_partition.block));
    sortBlock(block, metadata_snapshot->getSortingKey().expression);
    
    // 2. 创建 Part Builder
    auto new_part = data.createPart(
        part_name,
        data.choosePartType(expected_size, block.rows()),
        partition,
        min_block_number,
        max_block_number,
        data_part_storage
    );
    
    // 3. 写入数据
    auto writer = new_part->getWriter(metadata_snapshot, columns, ...);
    writer->write(block);
    writer->finish(/*sync=*/ false);
    
    return TemporaryPart{std::move(new_part), ...};
}
```

## 6. 数据合并（Merge）

### 6.1 合并策略

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph MergeStrategy["**合并策略**"]
        Simple["**Simple**<br/>基础合并"]
        TTL["**TTL**<br/>过期数据合并"]
        Aggressive["**Aggressive**<br/>OPTIMIZE FINAL"]
    end
    
    subgraph Selection["**Part 选择**"]
        S1["选择相邻 Parts"]
        S2["计算合并代价"]
        S3["考虑磁盘空间"]
        S4["考虑正在进行的操作"]
    end
    
    Simple --> S1
    S1 --> S2
    S2 --> S3
    S3 --> S4
```

### 6.2 合并流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant BG as **Background Thread**
    participant MM as **MergerMutator**
    participant P as **Parts**
    participant D as **Disk**
    
    BG->>MM: 触发合并检查
    MM->>P: 选择待合并Parts
    P-->>MM: Parts列表
    MM->>MM: 创建合并任务
    MM->>D: 读取源Parts数据
    MM->>MM: 多路归并排序
    MM->>D: 写入新Part
    MM->>P: 标记旧Parts为过时
    P->>P: 添加新Part到活跃集合
    BG->>D: 延迟删除旧Parts
```

### 6.3 Part 命名规则

Part 名称格式：`{partition}_{min_block}_{max_block}_{level}`

```
all_1_1_0    # 第一个Part，block=1，level=0
all_2_2_0    # 第二个Part，block=2，level=0
all_1_2_1    # 合并后的Part，block=1-2，level=1
all_3_3_0    # 第三个Part
all_1_3_2    # 再次合并，level=2
```

## 7. MergeTree 变体引擎

### 7.1 引擎家族

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    MT["**MergeTree**<br/>基础引擎"] --> RMT["**ReplacingMergeTree**<br/>去重保留最新"]
    MT --> SMT["**SummingMergeTree**<br/>相同主键求和"]
    MT --> AMT["**AggregatingMergeTree**<br/>预聚合存储"]
    MT --> CMT["**CollapsingMergeTree**<br/>折叠标记行"]
    MT --> VCMT["**VersionedCollapsingMergeTree**<br/>版本化折叠"]
    MT --> GMT["**GraphiteMergeTree**<br/>Graphite数据"]
    
    RMT --> RRMT["**ReplicatedReplacingMergeTree**"]
    SMT --> RSMT["**ReplicatedSummingMergeTree**"]
    AMT --> RAMT["**ReplicatedAggregatingMergeTree**"]
```

### 7.2 各引擎对比

| 引擎 | 合并行为 | 适用场景 |
|------|---------|---------|
| **MergeTree** | 无特殊处理 | 通用分析 |
| **ReplacingMergeTree** | 相同排序键保留最新行 | 数据更新、CDC |
| **SummingMergeTree** | 相同主键数值列求和 | 实时汇总统计 |
| **AggregatingMergeTree** | 合并聚合状态 | 物化视图、预聚合 |
| **CollapsingMergeTree** | 根据 Sign 折叠/删除行 | 实时更新、删除 |
| **VersionedCollapsingMergeTree** | 带版本的折叠 | 乱序数据更新 |

### 7.3 SummingMergeTree 示例

```sql
CREATE TABLE summing_example
(
    date Date,
    user_id UInt32,
    page_views UInt64,
    clicks UInt64
)
ENGINE = SummingMergeTree((page_views, clicks))
PARTITION BY toYYYYMM(date)
ORDER BY (date, user_id);

-- 插入数据
INSERT INTO summing_example VALUES ('2024-01-01', 1, 100, 10);
INSERT INTO summing_example VALUES ('2024-01-01', 1, 50, 5);

-- 合并后结果：date=2024-01-01, user_id=1, page_views=150, clicks=15
```

## 8. 数据读取流程

### 8.1 读取架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    Query["**SELECT 查询**"] --> PP["**Partition Pruning**<br/>分区裁剪"]
    PP --> PS["**Part Selection**<br/>Part选择"]
    PS --> KC["**Key Condition**<br/>主键过滤"]
    KC --> MR["**Mark Ranges**<br/>确定读取范围"]
    MR --> Pool["**Read Pool**<br/>并行读取池"]
    Pool --> Stream["**Data Stream**<br/>数据流"]
    Stream --> Result["**结果集**"]
```

### 8.2 并行读取

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph ReadPool["**MergeTreeReadPool**"]
        T1["**Thread 1**"]
        T2["**Thread 2**"]
        T3["**Thread 3**"]
        T4["**Thread N**"]
    end
    
    subgraph Tasks["**读取任务**"]
        Task1["Part1: Mark 0-10"]
        Task2["Part1: Mark 11-20"]
        Task3["Part2: Mark 0-15"]
        Task4["Part3: Mark 0-5"]
    end
    
    Tasks --> T1
    Tasks --> T2
    Tasks --> T3
    Tasks --> T4
    
    T1 --> Merge["**合并结果**"]
    T2 --> Merge
    T3 --> Merge
    T4 --> Merge
```

## 9. 数据压缩

### 9.1 压缩算法支持

| 算法 | 特点 | 适用场景 |
|------|------|---------|
| **LZ4** | 速度快，压缩率中等 | 默认选择 |
| **ZSTD** | 压缩率高，速度适中 | 冷数据、归档 |
| **LZ4HC** | LZ4高压缩版本 | 平衡场景 |
| **NONE** | 不压缩 | 已压缩数据 |
| **Delta** | 差值编码 | 时序数据 |
| **DoubleDelta** | 双差值编码 | 时间戳列 |
| **Gorilla** | 浮点数压缩 | 传感器数据 |
| **T64** | 64位整数压缩 | 整数列 |

### 9.2 压缩配置

```sql
CREATE TABLE compressed_example
(
    timestamp DateTime CODEC(DoubleDelta, LZ4),
    value Float64 CODEC(Gorilla, ZSTD),
    message String CODEC(ZSTD(3)),
    id UInt64 CODEC(T64, LZ4)
)
ENGINE = MergeTree()
ORDER BY timestamp;
```

## 10. TTL（数据生命周期）

### 10.1 TTL 类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph TTLTypes["**TTL 类型**"]
        Row["**行级 TTL**<br/>删除过期行"]
        Column["**列级 TTL**<br/>清除过期列"]
        Move["**移动 TTL**<br/>迁移到冷存储"]
        Recompress["**重压缩 TTL**<br/>更换压缩算法"]
        Group["**分组 TTL**<br/>聚合后删除"]
    end
```

### 10.2 TTL 示例

```sql
CREATE TABLE ttl_example
(
    event_time DateTime,
    user_id UInt32,
    event_type String,
    details String TTL event_time + INTERVAL 7 DAY  -- 列级TTL
)
ENGINE = MergeTree()
PARTITION BY toYYYYMM(event_time)
ORDER BY (event_time, user_id)
TTL 
    event_time + INTERVAL 30 DAY TO VOLUME 'cold',     -- 移动到冷存储
    event_time + INTERVAL 90 DAY DELETE,               -- 删除数据
    event_time + INTERVAL 14 DAY RECOMPRESS CODEC(ZSTD(9)); -- 重压缩
```

## 11. 性能优化建议

### 11.1 主键设计

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph GoodKey["**✓ 好的主键设计**"]
        G1["低基数列在前"]
        G2["常用查询条件列"]
        G3["按查询频率排序"]
    end
    
    subgraph BadKey["**✗ 避免的设计**"]
        B1["高基数列在前"]
        B2["不常查询的列"]
        B3["太多列作为主键"]
    end
```

### 11.2 最佳实践

| 方面 | 建议 |
|------|------|
| **分区** | 每个分区 1-1000 万行，避免过多分区 |
| **主键** | 3-5 列，按基数从低到高排列 |
| **批量写入** | 每批 10000+ 行，避免频繁小批量 |
| **压缩** | LZ4 用于热数据，ZSTD 用于冷数据 |
| **索引粒度** | 默认 8192，大表可适当增加 |

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [02_modules.md](02_modules.md) - 核心模块详解
- [04_replication.md](04_replication.md) - 复制原理
- [05_backup.md](05_backup.md) - 备份原理


