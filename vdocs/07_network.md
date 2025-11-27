# ClickHouse 网络模型详解

## 1. 网络模型概述

ClickHouse 支持多种网络协议和连接方式，提供灵活的客户端接入选项。

### 1.1 支持的协议

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Protocols["**支持的协议**"]
        Native["**Native Protocol**<br/>TCP 9000端口"]
        HTTP["**HTTP/HTTPS**<br/>8123/8443端口"]
        MySQL["**MySQL Protocol**<br/>9004端口"]
        PostgreSQL["**PostgreSQL Protocol**<br/>9005端口"]
        GRPC["**gRPC**<br/>9100端口"]
        Interserver["**Interserver HTTP**<br/>9009端口"]
    end
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Server/TCPHandler.h/cpp` | Native 协议处理 |
| `src/Server/HTTPHandler.h/cpp` | HTTP 协议处理 |
| `src/Server/MySQLHandler.h/cpp` | MySQL 协议处理 |
| `src/Server/PostgreSQLHandler.h/cpp` | PostgreSQL 协议处理 |
| `src/Server/GRPCServer.h/cpp` | gRPC 服务 |

## 2. Native 协议

### 2.1 协议架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant S as **Server**
    
    C->>S: Hello (协议版本、客户端信息)
    S-->>C: Hello Response (服务器信息)
    
    C->>S: Query (SQL语句)
    S-->>C: Data (结果数据块)
    S-->>C: Data (结果数据块)
    S-->>C: Progress (进度信息)
    S-->>C: EndOfStream
    
    Note over C,S: 保持连接复用
```

### 2.2 数据包类型

```cpp
// src/Core/Protocol.h
namespace Protocol
{
    namespace Client
    {
        enum Enum
        {
            Hello = 0,              /// 客户端问候
            Query = 1,              /// 查询请求
            Data = 2,               /// 数据块
            Cancel = 3,             /// 取消查询
            Ping = 4,               /// 心跳
            TablesStatusRequest = 5, /// 表状态请求
            KeepAlive = 6,          /// 保活
            Scalar = 7,             /// 标量子查询数据
            IgnoredPartUUIDs = 8,   /// 忽略的Part UUID
            ReadTaskResponse = 9,   /// 读任务响应
            MergeTreeReadTaskResponse = 10,
            SSHChallengeRequest = 11,
            SSHChallengeResponse = 12,
            QueryPlan = 13,         /// 查询计划
        };
    }
    
    namespace Server
    {
        enum Enum
        {
            Hello = 0,              /// 服务器问候
            Data = 1,               /// 数据块
            Exception = 2,          /// 异常信息
            Progress = 3,           /// 进度更新
            Pong = 4,               /// 心跳响应
            EndOfStream = 5,        /// 流结束
            ProfileInfo = 6,        /// 性能信息
            Totals = 7,             /// 总计行
            Extremes = 8,           /// 极值
            TablesStatusResponse = 9,
            Log = 10,               /// 日志信息
            TableColumns = 11,      /// 表列信息
            PartUUIDs = 12,
            ReadTaskRequest = 13,
            ProfileEvents = 14,     /// 性能事件
            MergeTreeAllRangesAnnouncement = 15,
            MergeTreeReadTaskRequest = 16,
            TimezoneUpdate = 17,
            SSHChallenge = 18,
        };
    }
}
```

### 2.3 TCPHandler 处理流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
flowchart TB
    Start["**接收连接**"] --> Hello["**接收Hello**<br/>验证协议版本"]
    Hello --> Auth["**认证**<br/>用户名/密码"]
    Auth --> Loop["**请求循环**"]
    
    Loop --> Receive["接收请求包"]
    Receive --> Parse["解析包类型"]
    
    Parse --> Query["**Query**<br/>执行查询"]
    Parse --> Data["**Data**<br/>接收数据(INSERT)"]
    Parse --> Ping["**Ping**<br/>返回Pong"]
    Parse --> Cancel["**Cancel**<br/>取消查询"]
    
    Query --> Execute["**执行查询**"]
    Execute --> SendResult["发送结果"]
    SendResult --> Loop
    
    Data --> Insert["**处理INSERT**"]
    Insert --> Loop
```

## 3. HTTP 接口

### 3.1 HTTP 接口特点

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph HTTPFeatures["**HTTP 接口特性**"]
        F1["**RESTful 风格**<br/>简单易用"]
        F2["**支持压缩**<br/>gzip/br/deflate"]
        F3["**多种格式**<br/>JSON/CSV/TSV等"]
        F4["**流式响应**<br/>大结果集分块"]
        F5["**批量查询**<br/>多语句执行"]
    end
```

### 3.2 请求格式

```bash
# GET 请求 - URL参数
curl 'http://localhost:8123/?query=SELECT%201'

# POST 请求 - 请求体
curl 'http://localhost:8123/' \
  -d 'SELECT * FROM system.tables LIMIT 10'

# 带认证
curl 'http://localhost:8123/' \
  -u 'user:password' \
  -d 'SELECT 1'

# 指定数据库
curl 'http://localhost:8123/?database=my_db' \
  -d 'SELECT * FROM my_table'

# 指定输出格式
curl 'http://localhost:8123/?default_format=JSON' \
  -d 'SELECT * FROM system.one'

# INSERT 数据
curl 'http://localhost:8123/' \
  -d "INSERT INTO my_table VALUES (1, 'a'), (2, 'b')"

# 从文件导入
curl 'http://localhost:8123/?query=INSERT%20INTO%20my_table%20FORMAT%20CSV' \
  --data-binary @data.csv
```

### 3.3 HTTPHandler 实现

```cpp
// src/Server/HTTPHandler.cpp
void HTTPHandler::processQuery(
    HTTPServerRequest & request,
    HTMLForm & params,
    HTTPServerResponse & response,
    Output & used_output,
    std::optional<CurrentThread::QueryScope> & query_scope)
{
    // 1. 解析查询参数
    auto query = getQuery(request, params, ...);
    
    // 2. 设置上下文
    auto context = getContext(request, params, ...);
    
    // 3. 执行查询
    executeQuery(
        query,
        response_out,
        /* is_interactive */ false,
        query_context,
        /* set_result_details */ [&response](...)
        { ... }
    );
}
```

### 3.4 端点说明

| 端点 | 说明 |
|------|------|
| `/` | 主查询端点 |
| `/ping` | 健康检查，返回 "Ok." |
| `/replicas_status` | 复制状态 |
| `/play` | Web UI 界面 |
| `/dashboard` | 仪表盘 |

## 4. MySQL 协议兼容

### 4.1 架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Clients["**MySQL 客户端**"]
        CLI["mysql CLI"]
        Connector["MySQL Connector"]
        Tools["MySQL Tools"]
    end
    
    subgraph Handler["**MySQLHandler**"]
        Auth["MySQL认证"]
        Protocol["协议转换"]
        Query["查询处理"]
    end
    
    subgraph CH["**ClickHouse**"]
        Engine["查询引擎"]
    end
    
    Clients --> Handler
    Handler --> CH
```

### 4.2 配置

```xml
<!-- config.xml -->
<mysql_port>9004</mysql_port>

<!-- 或使用 TCP 协议栈 -->
<protocols>
    <mysql>
        <port>9004</port>
        <host>0.0.0.0</host>
    </mysql>
</protocols>
```

### 4.3 使用示例

```bash
# 使用 MySQL 客户端连接
mysql -h localhost -P 9004 -u default --password=''

# 执行查询
mysql> SELECT version();
mysql> SHOW DATABASES;
mysql> USE system;
mysql> SHOW TABLES;
```

## 5. PostgreSQL 协议兼容

### 5.1 配置

```xml
<!-- config.xml -->
<postgresql_port>9005</postgresql_port>
```

### 5.2 使用示例

```bash
# 使用 psql 连接
psql -h localhost -p 9005 -U default

# 执行查询
\l              -- 列出数据库
\dt             -- 列出表
SELECT version();
```

## 6. gRPC 接口

### 6.1 配置

```xml
<!-- config.xml -->
<grpc_port>9100</grpc_port>
<grpc>
    <enable_ssl>false</enable_ssl>
    <ssl_cert_file>/path/to/cert.pem</ssl_cert_file>
    <ssl_key_file>/path/to/key.pem</ssl_key_file>
    <compression>deflate</compression>
    <compression_level>medium</compression_level>
</grpc>
```

### 6.2 Proto 定义

```protobuf
// src/Server/grpc_protos/clickhouse_grpc.proto
service ClickHouse {
    rpc ExecuteQuery(QueryInfo) returns (stream Result);
    rpc ExecuteQueryWithStreamInput(stream QueryInfo) returns (stream Result);
    rpc ExecuteQueryWithStreamIO(stream QueryInfo) returns (stream Result);
}

message QueryInfo {
    string query = 1;
    string query_id = 2;
    map<string, string> settings = 3;
    string database = 4;
    string user_name = 5;
    string password = 6;
    // ...
}

message Result {
    bytes output = 1;
    bytes totals = 2;
    bytes extremes = 3;
    repeated LogEntry logs = 4;
    Progress progress = 5;
    Stats stats = 6;
    Exception exception = 7;
    bool cancelled = 8;
}
```

## 7. 节点间通信

### 7.1 Interserver HTTP

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Interserver["**节点间通信**"]
        Fetch["**Part Fetch**<br/>数据复制"]
        Merge["**Remote Merge**<br/>远程合并"]
        DDL["**DDL 同步**<br/>表结构变更"]
    end
    
    subgraph Security["**安全机制**"]
        Secret["**interserver_http_credentials**<br/>共享密钥"]
        SSL["**HTTPS**<br/>TLS加密"]
    end
    
    Interserver --> Security
```

### 7.2 配置示例

```xml
<!-- config.xml -->
<interserver_http_port>9009</interserver_http_port>
<interserver_http_host>node1.example.com</interserver_http_host>

<!-- 认证配置 -->
<interserver_http_credentials>
    <user>interserver</user>
    <password>secret</password>
</interserver_http_credentials>

<!-- 或使用共享密钥 -->
<interserver_secret>cluster_secret_key</interserver_secret>
```

## 8. 连接池与复用

### 8.1 连接管理

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph ConnectionPool["**连接池**"]
        Active["活跃连接"]
        Idle["空闲连接"]
        Pending["等待连接"]
    end
    
    subgraph Settings["**关键配置**"]
        MaxConn["max_connections"]
        Timeout["keep_alive_timeout"]
        MaxReq["max_concurrent_queries"]
    end
    
    ConnectionPool --> Settings
```

### 8.2 配置参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `max_connections` | 最大连接数 | 4096 |
| `keep_alive_timeout` | 保活超时(秒) | 10 |
| `max_concurrent_queries` | 最大并发查询 | 100 |
| `max_server_memory_usage` | 最大内存使用 | 0(自动) |

## 9. SSL/TLS 加密

### 9.1 配置示例

```xml
<!-- config.xml -->
<https_port>8443</https_port>
<tcp_port_secure>9440</tcp_port_secure>

<openSSL>
    <server>
        <certificateFile>/path/to/server.crt</certificateFile>
        <privateKeyFile>/path/to/server.key</privateKeyFile>
        <dhParamsFile>/path/to/dhparam.pem</dhParamsFile>
        <verificationMode>none</verificationMode>
        <loadDefaultCAFile>true</loadDefaultCAFile>
        <cacheSessions>true</cacheSessions>
        <disableProtocols>sslv2,sslv3</disableProtocols>
        <preferServerCiphers>true</preferServerCiphers>
    </server>
    <client>
        <loadDefaultCAFile>true</loadDefaultCAFile>
        <cacheSessions>true</cacheSessions>
        <disableProtocols>sslv2,sslv3</disableProtocols>
        <preferServerCiphers>true</preferServerCiphers>
        <invalidCertificateHandler>
            <name>RejectCertificateHandler</name>
        </invalidCertificateHandler>
    </client>
</openSSL>
```

### 9.2 连接示例

```bash
# HTTPS 连接
curl 'https://localhost:8443/' \
  --cacert /path/to/ca.crt \
  -d 'SELECT 1'

# Native TLS 连接
clickhouse-client \
  --host localhost \
  --port 9440 \
  --secure
```

## 10. 网络优化

### 10.1 性能调优参数

```xml
<!-- config.xml -->
<max_threads>auto</max_threads>
<max_concurrent_queries>100</max_concurrent_queries>
<max_connections>4096</max_connections>

<!-- 接收/发送缓冲区 -->
<receive_timeout>300</receive_timeout>
<send_timeout>300</send_timeout>

<!-- TCP 设置 -->
<tcp_keep_alive_timeout>290</tcp_keep_alive_timeout>
<tcp_nodelay>true</tcp_nodelay>
```

### 10.2 压缩设置

```xml
<!-- 客户端-服务器压缩 -->
<network_compression>
    <method>lz4</method>
    <level>1</level>
</network_compression>
```

### 10.3 监控指标

```sql
-- 查看连接数
SELECT * FROM system.metrics WHERE metric LIKE '%Connection%';

-- 查看网络统计
SELECT * FROM system.events WHERE event LIKE '%Network%';

-- 查看当前查询
SELECT 
    query_id,
    user,
    client_hostname,
    elapsed,
    read_rows,
    written_rows
FROM system.processes;
```

## 11. 架构总图

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
graph TB
    subgraph Clients["**客户端**"]
        App["Application"]
        CLI["CLI Tools"]
        BI["BI Tools"]
    end
    
    subgraph Protocols["**协议层**"]
        Native["Native<br/>:9000"]
        HTTP["HTTP<br/>:8123"]
        MySQL["MySQL<br/>:9004"]
        PG["PostgreSQL<br/>:9005"]
        GRPC["gRPC<br/>:9100"]
    end
    
    subgraph Server["**服务器**"]
        Handler["Handler Pool"]
        Parser["Parser"]
        Executor["Executor"]
    end
    
    subgraph Internal["**内部通信**"]
        Interserver["Interserver<br/>:9009"]
        Keeper["Keeper<br/>:9181"]
    end
    
    Clients --> Protocols
    Protocols --> Server
    Server <--> Internal
```

## 12. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [02_modules.md](02_modules.md) - 核心模块详解
- [06_ha.md](06_ha.md) - 高可用方案
- [08_transaction.md](08_transaction.md) - 事务系统


