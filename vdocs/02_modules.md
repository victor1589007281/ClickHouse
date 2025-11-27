# ClickHouse 核心模块详解

## 1. 模块架构总览

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph Frontend["**前端模块 Frontend**"]
        Parser["**Parsers**<br/>SQL解析"]
        Analyzer["**Analyzer**<br/>语义分析"]
        Planner["**Planner**<br/>查询规划"]
    end
    
    subgraph Core["**核心模块 Core**"]
        Interpreters["**Interpreters**<br/>查询解释器"]
        Processors["**Processors**<br/>数据处理器"]
        Pipeline["**QueryPipeline**<br/>执行管道"]
    end
    
    subgraph Data["**数据模块 Data**"]
        Columns["**Columns**<br/>列数据"]
        DataTypes["**DataTypes**<br/>数据类型"]
        Functions["**Functions**<br/>标量函数"]
        AggregateFunctions["**AggregateFunctions**<br/>聚合函数"]
    end
    
    subgraph Storage["**存储模块 Storage**"]
        Storages["**Storages**<br/>表引擎"]
        Disks["**Disks**<br/>磁盘抽象"]
        IO["**IO**<br/>输入输出"]
    end
    
    subgraph Infra["**基础设施 Infrastructure**"]
        Common["**Common**<br/>通用工具"]
        Access["**Access**<br/>权限控制"]
        Coordination["**Coordination**<br/>分布式协调"]
    end
    
    Parser --> Analyzer
    Analyzer --> Planner
    Planner --> Interpreters
    Interpreters --> Processors
    Processors --> Pipeline
    
    Pipeline --> Columns
    Pipeline --> Functions
    Pipeline --> AggregateFunctions
    
    Functions --> DataTypes
    AggregateFunctions --> DataTypes
    Columns --> DataTypes
    
    Pipeline --> Storages
    Storages --> Disks
    Storages --> IO
    
    Interpreters --> Access
    Storages --> Coordination
    
    style Frontend fill:#E8F4FD,stroke:#4A90D9
    style Core fill:#FFF4E6,stroke:#E6A23C
    style Data fill:#E8F5E8,stroke:#67C23A
    style Storage fill:#FDF6EC,stroke:#E6A23C
    style Infra fill:#F5F7FA,stroke:#909399
```

## 2. Parser 模块（SQL 解析器）

### 2.1 模块位置
`src/Parsers/`

### 2.2 核心功能
将 SQL 文本解析为抽象语法树（AST）

### 2.3 关键类

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
classDiagram
    class IAST {
        <<interface>>
        +getID() String
        +clone() ASTPtr
        +formatImpl() void
    }
    
    class ASTSelectQuery {
        +select()
        +from()
        +where()
        +groupBy()
        +orderBy()
    }
    
    class ASTInsertQuery {
        +table_id
        +columns
        +data
    }
    
    class ASTCreateQuery {
        +database
        +table
        +columns_list
        +storage
    }
    
    class IParser {
        <<interface>>
        +parse() bool
        +getName() String
    }
    
    class ParserSelectQuery {
        +parse()
    }
    
    class ParserInsertQuery {
        +parse()
    }
    
    IAST <|-- ASTSelectQuery
    IAST <|-- ASTInsertQuery
    IAST <|-- ASTCreateQuery
    IParser <|-- ParserSelectQuery
    IParser <|-- ParserInsertQuery
```

### 2.4 解析流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant SQL as **SQL Text**
    participant Lexer as **Lexer**
    participant Parser as **Parser**
    participant AST as **AST**
    
    SQL->>Lexer: 输入SQL字符串
    Lexer->>Lexer: 词法分析
    Lexer->>Parser: Token流
    Parser->>Parser: 语法分析
    Parser->>AST: 构建AST节点
    AST-->>Parser: 返回ASTPtr
```

### 2.5 核心源码示例

```cpp
// src/Parsers/ParserQuery.cpp
bool ParserQuery::parseImpl(Pos & pos, ASTPtr & node, Expected & expected)
{
    ParserQueryWithOutput query_with_output_p(end, allow_settings_after_format_in_insert);
    ParserInsertQuery insert_p(end, allow_settings_after_format_in_insert);
    ParserUseQuery use_p;
    ParserSetQuery set_p;
    // ... 根据语句类型选择不同的解析器
}
```

## 3. Analyzer 模块（语义分析器）

### 3.1 模块位置
`src/Analyzer/`

### 3.2 核心功能
- 解析表和列的引用
- 类型推断和验证
- 表达式重写和优化
- 构建查询树（Query Tree）

### 3.3 处理流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    AST["**AST**<br/>抽象语法树"] --> Resolve["**解析标识符**<br/>表/列/函数"]
    Resolve --> TypeInfer["**类型推断**<br/>推导表达式类型"]
    TypeInfer --> Validate["**语义验证**<br/>检查语法正确性"]
    Validate --> Optimize["**表达式优化**<br/>常量折叠等"]
    Optimize --> QueryTree["**Query Tree**<br/>查询树"]
```

### 3.4 关键组件

| 组件 | 功能 | 源文件 |
|------|------|--------|
| **QueryAnalysisPass** | 主分析流程 | `QueryAnalysisPass.cpp` |
| **IdentifierResolver** | 标识符解析 | `IdentifierResolver.cpp` |
| **QueryTreeBuilder** | 构建查询树 | `QueryTreeBuilder.cpp` |
| **QueryTreePassManager** | 优化Pass管理 | `QueryTreePassManager.cpp` |

## 4. Interpreters 模块（解释器）

### 4.1 模块位置
`src/Interpreters/`

### 4.2 核心功能
执行具体的 SQL 语句，协调各模块完成查询

### 4.3 解释器类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph DDL["**DDL 解释器**"]
        Create["**InterpreterCreateQuery**<br/>CREATE TABLE/DATABASE"]
        Drop["**InterpreterDropQuery**<br/>DROP TABLE/DATABASE"]
        Alter["**InterpreterAlterQuery**<br/>ALTER TABLE"]
    end
    
    subgraph DML["**DML 解释器**"]
        Select["**InterpreterSelectQuery**<br/>SELECT"]
        Insert["**InterpreterInsertQuery**<br/>INSERT"]
        Delete["**InterpreterDeleteQuery**<br/>DELETE"]
    end
    
    subgraph System["**系统解释器**"]
        SystemQ["**InterpreterSystemQuery**<br/>SYSTEM命令"]
        Backup["**InterpreterBackupQuery**<br/>BACKUP/RESTORE"]
        Transaction["**InterpreterTransactionControlQuery**<br/>事务控制"]
    end
```

### 4.4 SELECT 查询执行流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant I as **Interpreter**
    participant P as **Planner**
    participant QP as **QueryPipeline**
    participant S as **Storage**
    participant E as **Executor**
    
    I->>P: 创建查询计划
    P->>P: 优化查询计划
    P->>QP: 构建执行管道
    QP->>S: 读取数据
    S-->>QP: 数据块(Block)
    QP->>E: 执行处理
    E-->>I: 返回结果
```

## 5. Processors 模块（数据处理器）

### 5.1 模块位置
`src/Processors/`

### 5.2 核心概念

Processors 采用 **Pull-Push** 混合模式的流水线架构：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Sources["**数据源 Sources**"]
        S1["**MergeTreeSource**"]
        S2["**RemoteSource**"]
    end
    
    subgraph Transforms["**变换器 Transforms**"]
        T1["**FilterTransform**<br/>过滤"]
        T2["**ExpressionTransform**<br/>表达式计算"]
        T3["**AggregatingTransform**<br/>聚合"]
        T4["**SortingTransform**<br/>排序"]
    end
    
    subgraph Sinks["**输出 Sinks**"]
        K1["**OutputFormatProcessor**"]
        K2["**RemoteSink**"]
    end
    
    S1 --> T1
    S2 --> T1
    T1 --> T2
    T2 --> T3
    T3 --> T4
    T4 --> K1
    T4 --> K2
```

### 5.3 核心类层次

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
classDiagram
    class IProcessor {
        <<abstract>>
        +work() Status
        +prepare() Status
        +getInputs() InputPorts
        +getOutputs() OutputPorts
    }
    
    class ISource {
        <<abstract>>
        +generate() Chunk
    }
    
    class ISimpleTransform {
        <<abstract>>
        +transform() void
    }
    
    class ISink {
        <<abstract>>
        +consume() void
    }
    
    IProcessor <|-- ISource
    IProcessor <|-- ISimpleTransform
    IProcessor <|-- ISink
    
    ISource <|-- MergeTreeSource
    ISimpleTransform <|-- FilterTransform
    ISimpleTransform <|-- ExpressionTransform
    ISink <|-- OutputFormatProcessor
```

### 5.4 数据块（Block）结构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Block["**Block 数据块**"]
        Header["**Header**<br/>列名和类型"]
        subgraph Cols["**Columns 列数据**"]
            C1["**Column 1**<br/>Int64"]
            C2["**Column 2**<br/>String"]
            C3["**Column 3**<br/>DateTime"]
        end
        Info["**Info**<br/>行数等信息"]
    end
```

## 6. Storages 模块（存储引擎）

### 6.1 模块位置
`src/Storages/`

### 6.2 存储引擎分类

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph MergeTreeFamily["**MergeTree 家族**"]
        MT["**MergeTree**"]
        RMT["**ReplicatedMergeTree**"]
        SMT["**SummingMergeTree**"]
        AMT["**AggregatingMergeTree**"]
        CMT["**CollapsingMergeTree**"]
        VCMT["**VersionedCollapsingMergeTree**"]
        ReMT["**ReplacingMergeTree**"]
    end
    
    subgraph LogFamily["**Log 家族**"]
        Log["**Log**"]
        StripeLog["**StripeLog**"]
        TinyLog["**TinyLog**"]
    end
    
    subgraph Special["**特殊引擎**"]
        Memory["**Memory**"]
        Buffer["**Buffer**"]
        Null["**Null**"]
        Set["**Set**"]
        Join["**Join**"]
    end
    
    subgraph Integration["**集成引擎**"]
        MySQL["**MySQL**"]
        PostgreSQL["**PostgreSQL**"]
        Kafka["**Kafka**"]
        S3["**S3**"]
        HDFS["**HDFS**"]
    end
    
    subgraph Distributed["**分布式引擎**"]
        Dist["**Distributed**"]
        MaterializedView["**MaterializedView**"]
        View["**View**"]
    end
```

### 6.3 IStorage 接口

```cpp
// src/Storages/IStorage.h
class IStorage : public std::enable_shared_from_this<IStorage>
{
public:
    // 读取数据
    virtual void read(
        QueryPlan & query_plan,
        const Names & column_names,
        const StorageSnapshotPtr & storage_snapshot,
        SelectQueryInfo & query_info,
        ContextPtr context,
        QueryProcessingStage::Enum processed_stage,
        size_t max_block_size,
        size_t num_streams);
    
    // 写入数据
    virtual SinkToStoragePtr write(
        const ASTPtr & query,
        const StorageMetadataPtr & metadata_snapshot,
        ContextPtr context,
        bool async_insert);
    
    // 表结构修改
    virtual void alter(const AlterCommands & commands, ContextPtr context, AlterLockHolder & alter_lock_holder);
    
    // 优化
    virtual bool optimize(const ASTPtr & query, ...);
};
```

## 7. Functions 模块（函数库）

### 7.1 模块位置
- 标量函数: `src/Functions/`
- 聚合函数: `src/AggregateFunctions/`

### 7.2 函数类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Scalar["**标量函数 Scalar Functions**"]
        Math["**数学函数**<br/>abs, sqrt, pow..."]
        String["**字符串函数**<br/>concat, substring..."]
        Date["**日期函数**<br/>now, toDate..."]
        Logic["**逻辑函数**<br/>if, multiIf..."]
        TypeConv["**类型转换**<br/>toString, toInt..."]
    end
    
    subgraph Aggregate["**聚合函数 Aggregate Functions**"]
        Basic["**基础聚合**<br/>sum, count, avg..."]
        Statistical["**统计函数**<br/>stddev, variance..."]
        Quantile["**分位数**<br/>quantile, median..."]
        Unique["**去重统计**<br/>uniq, uniqExact..."]
    end
    
    subgraph WindowFunc["**窗口函数 Window Functions**"]
        Rank["**排名函数**<br/>row_number, rank..."]
        Lead["**偏移函数**<br/>lead, lag..."]
    end
```

### 7.3 函数注册机制

```cpp
// 函数注册示例
REGISTER_FUNCTION(Plus)
{
    factory.registerFunction<FunctionPlus>(
        FunctionDocumentation{
            .description = "Returns the sum of two values",
            .syntax = "plus(a, b)",
            .arguments = {{"a", "First value"}, {"b", "Second value"}},
            .returned_value = "Sum of a and b",
            .examples = {{"Example", "SELECT plus(1, 2)", "3"}}
        },
        FunctionFactory::CaseInsensitive
    );
}
```

## 8. Common 模块（通用工具库）

### 8.1 模块位置
`src/Common/`

### 8.2 核心组件

| 组件 | 功能 | 说明 |
|------|------|------|
| **ThreadPool** | 线程池 | 管理后台任务执行 |
| **MemoryTracker** | 内存追踪 | 监控和限制内存使用 |
| **Allocator** | 内存分配器 | 高效内存管理 |
| **ZooKeeper** | ZK客户端 | 分布式协调 |
| **Logger** | 日志系统 | 结构化日志记录 |
| **Config** | 配置管理 | XML配置解析 |

### 8.3 内存管理架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Memory["**内存管理**"]
        MT["**MemoryTracker**<br/>内存追踪器"]
        Allocator["**Allocator**<br/>内存分配器"]
        Arena["**Arena**<br/>内存池"]
        
        MT --> |"监控"| Allocator
        Allocator --> Arena
    end
    
    subgraph Levels["**追踪层级**"]
        Global["**Global**<br/>全局限制"]
        User["**User**<br/>用户限制"]
        Query["**Query**<br/>查询限制"]
        
        Global --> User
        User --> Query
    end
    
    Memory --> Levels
```

## 9. Access 模块（权限控制）

### 9.1 模块位置
`src/Access/`

### 9.2 权限模型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Entities["**访问实体**"]
        User["**User**<br/>用户"]
        Role["**Role**<br/>角色"]
        Quota["**Quota**<br/>配额"]
        RowPolicy["**RowPolicy**<br/>行级策略"]
        SettingsProfile["**SettingsProfile**<br/>设置配置"]
    end
    
    subgraph Storage["**存储方式**"]
        Memory["**MemoryAccessStorage**<br/>内存存储"]
        Disk["**DiskAccessStorage**<br/>磁盘存储"]
        Replicated["**ReplicatedAccessStorage**<br/>复制存储"]
        UsersConfig["**UsersConfigAccessStorage**<br/>配置文件"]
    end
    
    User --> Role
    Role --> RowPolicy
    User --> Quota
    User --> SettingsProfile
    
    Entities --> Storage
```

## 10. Coordination 模块（分布式协调）

### 10.1 模块位置
`src/Coordination/`

### 10.2 ClickHouse Keeper

ClickHouse 内置的 ZooKeeper 兼容实现：

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Keeper["**ClickHouse Keeper**"]
        Server["**KeeperServer**<br/>服务主体"]
        StateMachine["**KeeperStateMachine**<br/>状态机"]
        Storage["**KeeperStorage**<br/>数据存储"]
        Raft["**NuRaft**<br/>Raft共识"]
    end
    
    Server --> StateMachine
    StateMachine --> Storage
    Server --> Raft
    
    subgraph Features["**特性**"]
        F1["ZooKeeper协议兼容"]
        F2["更低资源消耗"]
        F3["更好的性能"]
        F4["内置于ClickHouse"]
    end
```

## 11. 模块交互图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant S as **Server**
    participant P as **Parser**
    participant A as **Analyzer**
    participant I as **Interpreter**
    participant PR as **Processors**
    participant ST as **Storage**
    
    C->>S: SQL Query
    S->>P: 解析SQL
    P->>A: AST
    A->>I: QueryTree
    I->>PR: 构建Pipeline
    PR->>ST: 读取数据
    ST-->>PR: Data Blocks
    PR->>PR: 处理数据
    PR-->>C: 返回结果
```

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [07_network.md](07_network.md) - 网络模型
- [08_transaction.md](08_transaction.md) - 事务系统


