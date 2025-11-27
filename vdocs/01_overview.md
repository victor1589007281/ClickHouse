# ClickHouse 总体架构概述

## 1. 项目简介

ClickHouse 是一个开源的列式数据库管理系统（DBMS），专为在线分析处理（OLAP）场景设计。它能够实时生成分析数据报告，具有以下核心特性：

- **列式存储**：数据按列存储，极大提高了分析查询的效率
- **向量化执行**：批量处理数据，充分利用 CPU 缓存和 SIMD 指令
- **数据压缩**：高效的压缩算法，减少存储空间和 I/O 开销
- **并行处理**：充分利用多核 CPU 进行并行查询
- **分布式架构**：支持数据分片和复制，实现水平扩展

## 2. 整体架构图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph Client["**客户端层 Client Layer**"]
        CLI["**clickhouse-client**<br/>命令行工具"]
        HTTP["**HTTP Interface**<br/>HTTP/HTTPS 接口"]
        JDBC["**JDBC/ODBC**<br/>数据库驱动"]
        Native["**Native Protocol**<br/>原生TCP协议"]
    end
    
    subgraph Server["**服务器层 Server Layer**"]
        TCPHandler["**TCPHandler**<br/>TCP连接处理"]
        HTTPHandler["**HTTPHandler**<br/>HTTP请求处理"]
        Parser["**Parser**<br/>SQL解析器"]
        Analyzer["**Analyzer**<br/>查询分析器"]
        Planner["**Planner**<br/>查询计划器"]
        Interpreter["**Interpreter**<br/>查询解释器"]
    end
    
    subgraph Execution["**执行层 Execution Layer**"]
        QueryPipeline["**QueryPipeline**<br/>查询管道"]
        Processors["**Processors**<br/>数据处理器"]
        Aggregator["**Aggregator**<br/>聚合器"]
    end
    
    subgraph Storage["**存储层 Storage Layer**"]
        MergeTree["**MergeTree**<br/>核心存储引擎"]
        Replicated["**ReplicatedMergeTree**<br/>复制表引擎"]
        Distributed["**Distributed**<br/>分布式表引擎"]
        Memory["**Memory/Log**<br/>内存/日志引擎"]
    end
    
    subgraph DataLayer["**数据层 Data Layer**"]
        Parts["**Data Parts**<br/>数据分片"]
        Columns["**Columns**<br/>列数据"]
        Index["**Primary Index**<br/>主键索引"]
        Mark["**Mark Files**<br/>标记文件"]
    end
    
    subgraph Coordination["**协调层 Coordination**"]
        ZK["**ZooKeeper/Keeper**<br/>分布式协调"]
    end
    
    CLI --> TCPHandler
    HTTP --> HTTPHandler
    JDBC --> TCPHandler
    Native --> TCPHandler
    
    TCPHandler --> Parser
    HTTPHandler --> Parser
    Parser --> Analyzer
    Analyzer --> Planner
    Planner --> Interpreter
    
    Interpreter --> QueryPipeline
    QueryPipeline --> Processors
    Processors --> Aggregator
    
    Aggregator --> MergeTree
    Aggregator --> Replicated
    Aggregator --> Distributed
    Aggregator --> Memory
    
    MergeTree --> Parts
    Parts --> Columns
    Parts --> Index
    Parts --> Mark
    
    Replicated --> ZK
    Distributed --> ZK
```

## 3. 核心组件说明

### 3.1 客户端层

| 组件 | 说明 | 源码位置 |
|------|------|---------|
| **clickhouse-client** | 官方命令行客户端，支持交互式查询 | `programs/client/` |
| **HTTP Interface** | RESTful API 接口，支持各种编程语言 | `src/Server/HTTPHandler.cpp` |
| **Native Protocol** | 高性能二进制协议，用于内部通信 | `src/Server/TCPHandler.cpp` |

### 3.2 服务器层

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant T as **TCPHandler**
    participant P as **Parser**
    participant A as **Analyzer**
    participant PL as **Planner**
    participant I as **Interpreter**
    participant E as **Executor**
    
    C->>T: 发送查询请求
    T->>P: 解析SQL语句
    P->>A: AST语法树
    A->>PL: 语义分析结果
    PL->>I: 查询计划
    I->>E: 执行计划
    E-->>C: 返回结果
```

### 3.3 执行层

执行层采用**流水线（Pipeline）**架构，核心组件包括：

- **QueryPipeline**: 查询执行管道，管理数据流转
- **Processors**: 数据处理单元，包括源（Source）、变换（Transform）、汇（Sink）
- **Aggregator**: 聚合处理器，支持两阶段聚合

### 3.4 存储层

ClickHouse 支持多种存储引擎，核心引擎如下：

| 引擎 | 特点 | 适用场景 |
|------|------|---------|
| **MergeTree** | 核心引擎，支持排序、分区、索引 | 大规模数据分析 |
| **ReplicatedMergeTree** | 支持数据复制的 MergeTree | 高可用生产环境 |
| **Distributed** | 分布式表引擎 | 多节点集群查询 |
| **Memory** | 内存引擎 | 临时数据、缓存 |

## 4. 数据流向

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
flowchart LR
    subgraph Write["**写入流程**"]
        direction TB
        W1["**INSERT 数据**"] --> W2["**内存 Buffer**"]
        W2 --> W3["**写入 Part**"]
        W3 --> W4["**后台 Merge**"]
    end
    
    subgraph Read["**读取流程**"]
        direction TB
        R1["**SELECT 查询**"] --> R2["**分区裁剪**"]
        R2 --> R3["**索引过滤**"]
        R3 --> R4["**并行读取**"]
        R4 --> R5["**聚合计算**"]
    end
    
    Write --> Storage[("**存储<br/>Data Parts**")]
    Storage --> Read
```

## 5. 目录结构概览

```
ClickHouse/
├── src/                    # 核心源代码
│   ├── Server/            # 服务器相关（TCP/HTTP处理器）
│   ├── Client/            # 客户端库
│   ├── Parsers/           # SQL 解析器
│   ├── Analyzer/          # 查询分析器
│   ├── Planner/           # 查询计划器
│   ├── Interpreters/      # 查询解释器
│   ├── Processors/        # 数据处理器
│   ├── QueryPipeline/     # 查询管道
│   ├── Storages/          # 存储引擎
│   │   └── MergeTree/     # MergeTree 系列引擎
│   ├── Columns/           # 列数据结构
│   ├── DataTypes/         # 数据类型
│   ├── Functions/         # 函数库
│   ├── AggregateFunctions/# 聚合函数
│   ├── Backups/           # 备份功能
│   ├── Coordination/      # 协调服务（Keeper）
│   └── Common/            # 通用工具库
├── programs/               # 可执行程序
│   ├── server/            # ClickHouse 服务器
│   ├── client/            # 命令行客户端
│   └── keeper/            # ClickHouse Keeper
├── tests/                  # 测试用例
└── docs/                   # 文档
```

## 6. 关键设计理念

### 6.1 列式存储优势

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Row["**行式存储**"]
        R1["Row1: id=1, name=A, value=100"]
        R2["Row2: id=2, name=B, value=200"]
        R3["Row3: id=3, name=C, value=300"]
    end
    
    subgraph Column["**列式存储**"]
        C1["**id列**: 1, 2, 3"]
        C2["**name列**: A, B, C"]
        C3["**value列**: 100, 200, 300"]
    end
    
    Row -->|"转换"| Column
```

**列式存储的优势：**
1. **高压缩比**：同一列数据类型相同，压缩效率更高
2. **减少 I/O**：只读取需要的列，减少磁盘访问
3. **向量化执行**：批量处理同类型数据，利用 SIMD 指令
4. **缓存友好**：连续内存访问，提高 CPU 缓存命中率

### 6.2 MergeTree 存储模型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6', 'tertiaryColor': '#E8F5E8'}}}%%
graph TB
    subgraph Table["**MergeTree 表**"]
        subgraph P1["**Partition 202401**"]
            Part1["**Part all_1_1_0**<br/>10000 rows"]
            Part2["**Part all_2_2_0**<br/>8000 rows"]
            Part3["**Part all_1_2_1**<br/>Merged 18000 rows"]
        end
        subgraph P2["**Partition 202402**"]
            Part4["**Part all_3_3_0**<br/>15000 rows"]
        end
    end
    
    Part1 -->|"Merge"| Part3
    Part2 -->|"Merge"| Part3
```

## 7. 性能特点

| 特性 | 说明 |
|------|------|
| **写入性能** | 支持批量插入，百万行/秒级别 |
| **查询性能** | 向量化执行，亿级数据秒级响应 |
| **压缩率** | 通常可达 10:1 以上 |
| **扩展性** | 线性扩展，支持 PB 级数据 |

## 8. 相关文档链接

- [02_modules.md](02_modules.md) - 核心模块详解
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [04_replication.md](04_replication.md) - 复制原理
- [05_backup.md](05_backup.md) - 备份原理
- [06_ha.md](06_ha.md) - 高可用方案
- [07_network.md](07_network.md) - 网络模型
- [08_transaction.md](08_transaction.md) - 事务系统和 MVCC
- [09_logging_recovery.md](09_logging_recovery.md) - 日志系统和崩溃恢复
- [10_use_cases.md](10_use_cases.md) - 使用场景和案例


