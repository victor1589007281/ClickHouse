# ClickHouse 事务系统与 MVCC 详解

## 1. 事务概述

ClickHouse 从 22.4 版本开始引入实验性的事务支持，主要用于 MergeTree 引擎。

### 1.1 事务特性

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Features["**事务特性**"]
        F1["**原子性 Atomicity**<br/>操作要么全部成功要么全部失败"]
        F2["**一致性 Consistency**<br/>数据始终处于一致状态"]
        F3["**隔离性 Isolation**<br/>MVCC快照隔离"]
        F4["**持久性 Durability**<br/>提交后永久保存"]
    end
    
    Note["注意: ClickHouse事务目前为实验性功能"]
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Interpreters/MergeTreeTransaction.h/cpp` | 事务对象 |
| `src/Interpreters/TransactionLog.h/cpp` | 事务日志 |
| `src/Common/TransactionID.h` | 事务ID定义 |
| `src/Interpreters/InterpreterTransactionControlQuery.cpp` | 事务控制语句 |

## 2. 事务架构

### 2.1 核心组件

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
graph TB
    subgraph Transaction["**事务系统**"]
        TxnLog["**TransactionLog**<br/>事务日志管理"]
        TxnObj["**MergeTreeTransaction**<br/>事务对象"]
        TxnID["**TransactionID**<br/>事务标识"]
    end
    
    subgraph Storage["**存储层**"]
        Parts["**Data Parts**<br/>数据分片"]
        Metadata["**Version Metadata**<br/>版本元数据"]
    end
    
    subgraph Coordination["**协调层**"]
        ZK["**ZooKeeper**<br/>分布式协调"]
    end
    
    TxnLog --> TxnObj
    TxnObj --> TxnID
    TxnObj --> Parts
    Parts --> Metadata
    TxnLog --> ZK
```

### 2.2 TransactionID 结构

```cpp
// src/Common/TransactionID.h
struct TransactionID
{
    /// 事务开始时的最新CSN（快照）
    CSN start_csn = 0;
    
    /// 本地事务序号
    LocalTID local_tid = 0;
    
    /// 发起事务的主机UUID
    UUID host_id = UUIDHelpers::Nil;
    
    // TID = (start_csn, local_tid, host_id)
    // 三元组唯一标识一个事务
};

/// 提交序列号 (Commit Sequence Number)
using CSN = UInt64;

namespace Tx
{
    const CSN UnknownCSN = 0;      /// 未知/未提交
    const CSN PrehistoricCSN = 1;  /// 事务系统启用前的数据
    const CSN CommittingCSN = 2;   /// 正在提交
    const CSN RolledBackCSN = std::numeric_limits<CSN>::max(); /// 已回滚
}
```

## 3. 事务状态机

### 3.1 状态转换

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
stateDiagram-v2
    [*] --> RUNNING: BEGIN
    RUNNING --> COMMITTING: COMMIT
    RUNNING --> ROLLED_BACK: ROLLBACK
    RUNNING --> ROLLED_BACK: Exception
    COMMITTING --> COMMITTED: 成功
    COMMITTING --> ROLLED_BACK: 失败
    COMMITTED --> [*]
    ROLLED_BACK --> [*]
```

### 3.2 MergeTreeTransaction 类

```cpp
// src/Interpreters/MergeTreeTransaction.h
class MergeTreeTransaction
{
public:
    enum State
    {
        RUNNING,      /// 运行中
        COMMITTING,   /// 提交中
        COMMITTED,    /// 已提交
        ROLLED_BACK,  /// 已回滚
    };
    
    const TransactionID tid;  /// 事务ID
    
    // 事务操作记录
    void addNewPart(const StoragePtr & storage, const DataPartPtr & new_part);
    void removeOldPart(const StoragePtr & storage, const DataPartPtr & part_to_remove);
    void addMutation(const StoragePtr & table, const String & mutation_id);
    
    CSN getSnapshot() const;   /// 获取快照CSN
    State getState() const;    /// 获取状态
    
private:
    std::atomic<CSN> snapshot;
    std::atomic<CSN> csn;      /// 提交序列号
    
    // 事务修改的数据
    DataPartsVector creating_parts;    /// 新创建的Parts
    DataPartsVector removing_parts;    /// 要删除的Parts
};
```

## 4. 事务日志 (TransactionLog)

### 4.1 日志架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph TxnLog["**TransactionLog**"]
        Latest["**latest_snapshot**<br/>最新可见快照"]
        TIDMap["**tid_to_csn**<br/>TID到CSN映射"]
        Running["**running_list**<br/>运行中事务"]
        Snapshots["**snapshots_in_use**<br/>使用中的快照"]
    end
    
    subgraph ZKLog["**ZooKeeper 日志节点**"]
        LogPath["/clickhouse/txn/log"]
        LogEntry1["csn-00001: TID1"]
        LogEntry2["csn-00002: TID2"]
        LogEntry3["csn-00003: TID3"]
    end
    
    TxnLog --> ZKLog
```

### 4.2 关键方法

```cpp
// src/Interpreters/TransactionLog.cpp
class TransactionLog
{
public:
    /// 获取最新可见快照
    CSN getLatestSnapshot() const;
    
    /// 开始新事务
    MergeTreeTransactionPtr beginTransaction();
    
    /// 提交事务
    CSN commitTransaction(const MergeTreeTransactionPtr & txn, bool throw_on_unknown_status);
    
    /// 回滚事务
    void rollbackTransaction(const MergeTreeTransactionPtr & txn) noexcept;
    
    /// 获取事务的CSN
    static CSN getCSN(const TransactionID & tid);
    
private:
    std::atomic<CSN> latest_snapshot;
    std::unordered_map<TIDHash, CSNEntry> tid_to_csn;
    std::unordered_map<TIDHash, MergeTreeTransactionPtr> running_list;
};
```

## 5. MVCC 实现

### 5.1 版本可见性

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Timeline["**时间线**"]
        T1["**T1 开始**<br/>snapshot=100"]
        T2["**T2 开始**<br/>snapshot=100"]
        T3["**T2 提交**<br/>csn=101"]
        T4["**T3 开始**<br/>snapshot=101"]
        T5["**T1 查询**<br/>看不到T2的修改"]
    end
    
    T1 --> T2 --> T3 --> T4 --> T5
```

### 5.2 Part 版本元数据

每个 Data Part 包含版本信息：

```cpp
// Part 版本信息
struct VersionMetadata
{
    TransactionID creation_tid;    /// 创建此Part的事务
    TransactionID removal_tid;     /// 删除此Part的事务（如果有）
    CSN creation_csn = 0;          /// 创建时的CSN
    CSN removal_csn = 0;           /// 删除时的CSN
};

// 可见性判断
bool isVisible(const VersionMetadata & version, CSN snapshot_csn)
{
    // Part对事务可见的条件：
    // 1. 创建CSN <= 快照CSN
    // 2. 未被删除 或 删除CSN > 快照CSN
    return version.creation_csn <= snapshot_csn 
        && (version.removal_csn == 0 || version.removal_csn > snapshot_csn);
}
```

### 5.3 快照隔离

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant T1 as **Transaction 1**
    participant T2 as **Transaction 2**
    participant Data as **Data Parts**
    
    Note over T1,Data: CSN = 100
    T1->>T1: BEGIN (snapshot=100)
    T2->>T2: BEGIN (snapshot=100)
    
    T2->>Data: INSERT Part_A
    T2->>T2: COMMIT (csn=101)
    
    Note over T1: T1 仍使用 snapshot=100
    T1->>Data: SELECT (看不到 Part_A)
    
    T1->>T1: COMMIT
```

## 6. 事务控制语句

### 6.1 语法

```sql
-- 开始事务
BEGIN TRANSACTION;

-- 提交事务
COMMIT;

-- 回滚事务
ROLLBACK;

-- 设置快照（时间旅行）
SET TRANSACTION SNAPSHOT <csn>;
```

### 6.2 使用示例

```sql
-- 启用事务支持
SET allow_experimental_transactions = 1;

-- 开始事务
BEGIN TRANSACTION;

-- 执行操作
INSERT INTO my_table VALUES (1, 'data1');
INSERT INTO my_table VALUES (2, 'data2');

-- 提交
COMMIT;

-- 或者回滚
-- ROLLBACK;
```

### 6.3 InterpreterTransactionControlQuery

```cpp
// src/Interpreters/InterpreterTransactionControlQuery.cpp
BlockIO InterpreterTransactionControlQuery::execute()
{
    const auto & tcl = query_ptr->as<const ASTTransactionControl &>();
    
    switch (tcl.action)
    {
        case ASTTransactionControl::BEGIN:
            return executeBegin(session_context);
        case ASTTransactionControl::COMMIT:
            return executeCommit(session_context);
        case ASTTransactionControl::ROLLBACK:
            return executeRollback(session_context);
        case ASTTransactionControl::SET_SNAPSHOT:
            return executeSetSnapshot(session_context, tcl.snapshot);
    }
}

BlockIO executeBegin(ContextMutablePtr session_context)
{
    // 检查没有嵌套事务
    if (session_context->getCurrentTransaction())
        throw Exception("Nested transactions are not supported");
    
    // 创建新事务
    auto txn = TransactionLog::instance().beginTransaction();
    session_context->initCurrentTransaction(txn);
    return {};
}

BlockIO executeCommit(ContextMutablePtr session_context)
{
    auto txn = session_context->getCurrentTransaction();
    CSN csn = TransactionLog::instance().commitTransaction(txn, ...);
    session_context->setCurrentTransaction(NO_TRANSACTION_PTR);
    return {};
}
```

## 7. 事务与 MergeTree

### 7.1 写入流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant T as **Transaction**
    participant MT as **MergeTree**
    participant P as **Parts**
    
    C->>T: BEGIN
    T->>T: 分配TID, 设置snapshot
    
    C->>MT: INSERT
    MT->>P: 创建新Part
    P->>P: 设置creation_tid
    MT->>T: addNewPart(part)
    
    C->>T: COMMIT
    T->>T: 分配CSN
    T->>P: 设置creation_csn
    T-->>C: 提交成功
```

### 7.2 读取流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    Query["**SELECT 查询**"] --> GetSnapshot["获取事务快照CSN"]
    GetSnapshot --> ScanParts["扫描所有Parts"]
    ScanParts --> CheckVisibility{"**检查可见性**<br/>creation_csn <= snapshot?<br/>removal_csn > snapshot?"}
    CheckVisibility -->|"可见"| Include["包含在结果中"]
    CheckVisibility -->|"不可见"| Skip["跳过"]
    Include --> Merge["合并结果"]
    Skip --> Merge
```

## 8. 限制与注意事项

### 8.1 当前限制

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Limitations["**当前限制**"]
        L1["❌ 不支持跨表事务"]
        L2["❌ 不支持分布式事务"]
        L3["❌ 不支持嵌套事务"]
        L4["⚠️ 实验性功能"]
        L5["⚠️ 只支持MergeTree"]
    end
```

### 8.2 配置要求

```sql
-- 启用事务支持
SET allow_experimental_transactions = 1;

-- 表需要支持事务
CREATE TABLE transactional_table (...)
ENGINE = MergeTree()
ORDER BY ...
SETTINGS support_transaction = 1;
```

## 9. Mutations 与事务

### 9.1 Mutation 事务性

```sql
-- Mutation 操作也可以在事务中
BEGIN TRANSACTION;

ALTER TABLE my_table UPDATE column1 = 'new_value' WHERE id = 1;
ALTER TABLE my_table DELETE WHERE id = 2;

COMMIT;
```

### 9.2 Mutation 可见性

Mutation 完成前，修改对其他事务不可见，直到 Mutation 完成并且源数据 Part 被标记为已删除。

## 10. 监控与诊断

### 10.1 系统表

```sql
-- 查看事务状态
SELECT * FROM system.transactions;

-- 查看 Part 版本信息
SELECT 
    name,
    creation_tid,
    removal_tid,
    creation_csn,
    removal_csn
FROM system.parts
WHERE table = 'my_table';
```

### 10.2 事务日志

```sql
-- 查看事务日志（如果启用）
SELECT * FROM system.transaction_log;
```

## 11. 最佳实践

### 11.1 使用建议

| 场景 | 建议 |
|------|------|
| **简单INSERT** | 不需要显式事务 |
| **多表操作** | 目前不支持，需分开处理 |
| **批量更新** | 使用Mutation + 事务 |
| **生产环境** | 谨慎使用，仍为实验性 |

### 11.2 性能考虑

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Performance["**性能影响**"]
        P1["事务增加额外开销"]
        P2["版本检查增加查询时间"]
        P3["需要ZK协调"]
    end
    
    subgraph Optimization["**优化建议**"]
        O1["短事务优于长事务"]
        O2["批量操作减少事务数"]
        O3["及时提交避免资源占用"]
    end
```

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [04_replication.md](04_replication.md) - 复制原理
- [09_logging_recovery.md](09_logging_recovery.md) - 日志与恢复


