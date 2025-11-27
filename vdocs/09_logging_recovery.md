# ClickHouse 日志系统与崩溃恢复详解

## 1. 日志系统概述

ClickHouse 有多层次的日志系统，包括服务器日志、查询日志、系统日志表等。

### 1.1 日志类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph LogTypes["**日志类型**"]
        Server["**服务器日志**<br/>运行状态、错误"]
        Query["**查询日志**<br/>SQL执行记录"]
        Part["**Part日志**<br/>数据分片操作"]
        Metric["**指标日志**<br/>性能指标"]
        Trace["**跟踪日志**<br/>调试信息"]
    end
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Loggers/Loggers.h/cpp` | 日志配置管理 |
| `src/Interpreters/QueryLog.cpp` | 查询日志 |
| `src/Interpreters/PartLog.cpp` | Part操作日志 |
| `src/Common/Logger.h` | 日志基础设施 |

## 2. 服务器日志

### 2.1 日志配置

```xml
<!-- config.xml -->
<logger>
    <!-- 日志级别: trace, debug, information, warning, error -->
    <level>information</level>
    
    <!-- 主日志文件 -->
    <log>/var/log/clickhouse-server/clickhouse-server.log</log>
    
    <!-- 错误日志文件 -->
    <errorlog>/var/log/clickhouse-server/clickhouse-server.err.log</errorlog>
    
    <!-- 日志轮转大小 -->
    <size>1000M</size>
    
    <!-- 保留文件数 -->
    <count>10</count>
    
    <!-- 控制台输出 -->
    <console>1</console>
    
    <!-- 格式化 -->
    <formatting>
        <type>json</type>
    </formatting>
</logger>
```

### 2.2 日志格式

```
2024.01.15 10:30:45.123456 [ 12345 ] {query-id} <Information> executeQuery: 
Read 1000000 rows, 100.00 MiB in 0.5 sec., 2000000 rows/sec., 200.00 MiB/sec.
```

### 2.3 日志级别配置

```xml
<!-- 按组件配置日志级别 -->
<logger>
    <level>information</level>
    <levels>
        <default>debug</default>
        <Backup>trace</Backup>
        <MergeTree>debug</MergeTree>
        <QueryPipeline>warning</QueryPipeline>
    </levels>
</logger>
```

## 3. 系统日志表

### 3.1 日志表概览

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph SystemLogs["**系统日志表**"]
        QueryLog["**query_log**<br/>查询执行日志"]
        QueryThreadLog["**query_thread_log**<br/>线程级日志"]
        PartLog["**part_log**<br/>Part操作日志"]
        TraceLog["**trace_log**<br/>采样跟踪"]
        MetricLog["**metric_log**<br/>指标日志"]
        CrashLog["**crash_log**<br/>崩溃日志"]
        TextLog["**text_log**<br/>文本日志"]
    end
```

### 3.2 query_log 表

```sql
-- 查询日志结构
SELECT 
    event_date,
    event_time,
    query_id,
    query_kind,
    query,
    user,
    client_hostname,
    read_rows,
    read_bytes,
    written_rows,
    written_bytes,
    result_rows,
    result_bytes,
    memory_usage,
    query_duration_ms,
    exception,
    stack_trace
FROM system.query_log
WHERE event_date = today()
ORDER BY event_time DESC
LIMIT 10;
```

### 3.3 配置日志表

```xml
<!-- config.xml -->
<query_log>
    <database>system</database>
    <table>query_log</table>
    <!-- 刷新间隔(毫秒) -->
    <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    <!-- 分区键 -->
    <partition_by>toYYYYMM(event_date)</partition_by>
    <!-- TTL -->
    <ttl>event_date + INTERVAL 30 DAY DELETE</ttl>
</query_log>

<part_log>
    <database>system</database>
    <table>part_log</table>
    <flush_interval_milliseconds>7500</flush_interval_milliseconds>
    <partition_by>toYYYYMM(event_date)</partition_by>
</part_log>
```

## 4. Part 操作日志

### 4.1 part_log 结构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph PartEvents["**Part 事件类型**"]
        New["**NewPart**<br/>新Part创建"]
        Merge["**MergeParts**<br/>Part合并"]
        Download["**DownloadPart**<br/>Part下载"]
        Remove["**RemovePart**<br/>Part删除"]
        Mutate["**MutatePart**<br/>Part变异"]
        Move["**MovePart**<br/>Part移动"]
    end
```

### 4.2 查询示例

```sql
-- 查看Part操作历史
SELECT 
    event_type,
    event_date,
    event_time,
    table,
    part_name,
    rows,
    size_in_bytes,
    duration_ms,
    error
FROM system.part_log
WHERE database = 'my_db' AND table = 'my_table'
ORDER BY event_time DESC
LIMIT 20;

-- 统计Part操作
SELECT 
    event_type,
    count() AS count,
    sum(rows) AS total_rows,
    sum(size_in_bytes) AS total_bytes,
    avg(duration_ms) AS avg_duration
FROM system.part_log
WHERE event_date = today()
GROUP BY event_type;
```

## 5. 崩溃恢复机制

### 5.1 恢复架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    Start["**服务器启动**"] --> CheckData["**检查数据目录**"]
    CheckData --> ScanParts["**扫描Parts**"]
    ScanParts --> ValidateParts["**验证Part完整性**"]
    
    ValidateParts --> Broken{"**发现损坏Part?**"}
    Broken -->|"是"| DetachBroken["移动到detached"]
    Broken -->|"否"| LoadMetadata["**加载元数据**"]
    
    DetachBroken --> LoadMetadata
    LoadMetadata --> CheckTmp["**清理临时文件**"]
    CheckTmp --> LoadTables["**加载表结构**"]
    LoadTables --> SyncReplica["**同步副本(如果是复制表)**"]
    SyncReplica --> Ready["**服务就绪**"]
```

### 5.2 Part 完整性检查

```cpp
// src/Storages/MergeTree/checkDataPart.cpp
IMergeTreeDataPart::Checksums checkDataPart(
    MergeTreeData::DataPartPtr data_part,
    bool require_checksums,
    std::function<bool()> is_cancelled)
{
    // 1. 检查 checksums.txt 是否存在
    // 2. 验证每个文件的校验和
    // 3. 检查 columns.txt
    // 4. 检查 count.txt
    // 5. 返回验证结果
}
```

### 5.3 自动修复

```sql
-- 检查表数据完整性
CHECK TABLE my_table;

-- 检查所有Part
CHECK ALL TABLES;

-- 检查特定Part
CHECK TABLE my_table PARTITION '2024-01';
```

## 6. WAL (Write-Ahead Log)

### 6.1 内存表 WAL

对于 Memory 引擎，可以启用 WAL 以持久化数据：

```sql
-- 创建带 WAL 的内存表
CREATE TABLE memory_with_wal (...)
ENGINE = Memory()
SETTINGS min_rows_to_keep = 0;
```

### 6.2 MergeTree WAL (实验性)

```xml
<!-- 启用 in_memory_parts 的 WAL -->
<merge_tree>
    <in_memory_parts_enable_wal>1</in_memory_parts_enable_wal>
</merge_tree>
```

## 7. 临时文件清理

### 7.1 临时目录

```
/var/lib/clickhouse/
├── data/
│   └── database/
│       └── table/
│           ├── all_1_1_0/           # 正式Part
│           ├── tmp_insert_xxx/       # INSERT临时目录
│           ├── tmp_merge_xxx/        # Merge临时目录
│           └── tmp_fetch_xxx/        # Fetch临时目录
├── tmp/                              # 全局临时目录
└── shadow/                           # FREEZE快照目录
```

### 7.2 启动时清理

```cpp
// 启动时自动清理临时文件
void MergeTreeData::clearOldTemporaryDirectories(
    const MergeTreeDataMergerMutator & merger_mutator,
    size_t custom_directories_lifetime_seconds,
    const Context & context)
{
    // 删除超时的临时目录
    // 默认超时: 86400秒 (1天)
}
```

### 7.3 手动清理

```sql
-- 清理旧的临时目录
SYSTEM DROP TEMPORARY TABLE ...;

-- 清理未完成的mutations
SYSTEM KILL MUTATION WHERE ...;
```

## 8. 复制表恢复

### 8.1 恢复流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant R as **Replica**
    participant ZK as **ZooKeeper**
    participant Other as **Other Replica**
    
    Note over R: 服务器重启
    R->>ZK: 重新连接
    R->>ZK: 检查元数据
    
    R->>R: 扫描本地Parts
    R->>ZK: 获取ZK中的Parts列表
    
    R->>R: 对比本地与ZK
    
    alt 本地缺少Part
        R->>Other: Fetch缺失的Part
        Other-->>R: Part数据
        R->>ZK: 更新状态
    end
    
    alt 本地多余Part
        R->>R: 移除多余Part
    end
    
    R->>ZK: 处理复制队列
    R->>ZK: 标记为活跃
```

### 8.2 手动恢复命令

```sql
-- 同步副本状态
SYSTEM SYNC REPLICA table_name;

-- 重启复制
SYSTEM RESTART REPLICA table_name;

-- 恢复副本元数据
SYSTEM RESTORE REPLICA table_name;

-- 从其他副本恢复
SYSTEM RESTORE REPLICA table_name FROM ...;
```

## 9. 崩溃诊断

### 9.1 crash_log 表

```sql
-- 查看崩溃日志
SELECT 
    event_time,
    signal,
    thread_id,
    query_id,
    trace,
    trace_full
FROM system.crash_log
ORDER BY event_time DESC;
```

### 9.2 核心转储配置

```xml
<!-- config.xml -->
<core_dump>
    <!-- 启用核心转储 -->
    <enable>true</enable>
    <!-- 转储路径 -->
    <core_path>/var/lib/clickhouse/cores/</core_path>
</core_dump>
```

### 9.3 分析工具

```bash
# 使用 gdb 分析核心转储
gdb /usr/bin/clickhouse /var/lib/clickhouse/cores/core.12345

# 查看堆栈
(gdb) bt full

# 使用 clickhouse-server 内置符号
clickhouse-server --stacktrace < /dev/null
```

## 10. 监控告警

### 10.1 关键监控指标

| 指标 | 说明 | 告警阈值 |
|------|------|---------|
| `BrokenDataPartsCount` | 损坏Part数量 | > 0 |
| `DelayedInserts` | 延迟INSERT数 | > 10 |
| `ReplicasMaxQueueSize` | 复制队列大小 | > 100 |
| `ZooKeeperExceptions` | ZK异常数 | > 0 |

### 10.2 Prometheus 指标

```yaml
# 关键恢复相关指标
clickhouse_broken_data_parts
clickhouse_delayed_inserts
clickhouse_replicas_sum_queue_size
clickhouse_zookeeper_exceptions
clickhouse_disk_space_reserved_for_merge
```

## 11. 最佳实践

### 11.1 日志配置建议

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Production["**生产环境建议**"]
        P1["日志级别: warning/error"]
        P2["query_log TTL: 30天"]
        P3["日志轮转: 1GB/10个"]
        P4["定期归档分析"]
    end
    
    subgraph Development["**开发环境建议**"]
        D1["日志级别: debug/trace"]
        D2["启用text_log"]
        D3["启用trace_log"]
        D4["较短的保留期"]
    end
```

### 11.2 恢复检查清单

```
□ 检查服务器日志是否有错误
□ 检查 system.crashes 是否有记录
□ 检查 system.part_log 中的失败操作
□ 验证 system.replicas 状态
□ 运行 CHECK TABLE 验证数据
□ 检查磁盘空间是否充足
□ 验证 ZooKeeper 连接
□ 确认备份可用性
```

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [04_replication.md](04_replication.md) - 复制原理
- [05_backup.md](05_backup.md) - 备份原理
- [06_ha.md](06_ha.md) - 高可用方案


