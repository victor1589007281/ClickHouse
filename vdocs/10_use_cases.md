# ClickHouse 使用场景与案例详解

## 1. 使用场景概述

ClickHouse 是为 OLAP（在线分析处理）场景设计的列式数据库，适合以下场景。

### 1.1 典型应用场景

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Scenarios["**典型使用场景**"]
        Log["**日志分析**<br/>应用日志、访问日志"]
        BI["**商业智能**<br/>报表、仪表盘"]
        Metric["**监控指标**<br/>时序数据、APM"]
        Ad["**广告分析**<br/>点击流、归因"]
        IoT["**物联网**<br/>传感器数据"]
        Finance["**金融分析**<br/>交易数据、风控"]
    end
```

### 1.2 适合与不适合的场景

| 适合 ✓ | 不适合 ✗ |
|--------|----------|
| 大规模数据分析查询 | 高并发点查询 |
| 实时数据聚合统计 | 频繁更新删除 |
| 宽表(多列)分析 | OLTP 事务处理 |
| 时序数据存储分析 | 小数据量场景 |
| 批量数据导入 | Blob/文档存储 |

## 2. 日志分析场景

### 2.1 架构设计

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
graph LR
    subgraph Sources["**数据源**"]
        App["应用日志"]
        Web["访问日志"]
        Sys["系统日志"]
    end
    
    subgraph Collection["**采集层**"]
        Filebeat["Filebeat"]
        Fluentd["Fluentd"]
        Vector["Vector"]
    end
    
    subgraph Buffer["**缓冲层**"]
        Kafka["Kafka"]
    end
    
    subgraph Storage["**存储层**"]
        CH["ClickHouse"]
    end
    
    subgraph Analysis["**分析层**"]
        Grafana["Grafana"]
        Superset["Superset"]
        Custom["自定义"]
    end
    
    Sources --> Collection
    Collection --> Buffer
    Buffer --> CH
    CH --> Analysis
```

### 2.2 日志表设计

```sql
-- 应用日志表
CREATE TABLE app_logs ON CLUSTER cluster_logs
(
    timestamp DateTime64(3),
    date Date DEFAULT toDate(timestamp),
    service LowCardinality(String),
    host LowCardinality(String),
    level LowCardinality(String),
    logger String,
    thread String,
    message String,
    trace_id String,
    span_id String,
    
    -- 结构化字段
    user_id UInt64,
    request_id String,
    
    -- 扩展字段 (JSON)
    extra String
)
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/app_logs', '{replica}')
PARTITION BY toYYYYMM(date)
ORDER BY (service, timestamp)
TTL date + INTERVAL 90 DAY DELETE
SETTINGS index_granularity = 8192;

-- 分布式表
CREATE TABLE app_logs_distributed ON CLUSTER cluster_logs
AS app_logs
ENGINE = Distributed(cluster_logs, default, app_logs, sipHash64(service));
```

### 2.3 常用查询

```sql
-- 错误日志统计
SELECT 
    toStartOfHour(timestamp) AS hour,
    service,
    count() AS error_count
FROM app_logs
WHERE level = 'ERROR' 
  AND date >= today() - 7
GROUP BY hour, service
ORDER BY hour DESC, error_count DESC;

-- 慢请求分析
SELECT 
    service,
    quantile(0.95)(duration_ms) AS p95,
    quantile(0.99)(duration_ms) AS p99,
    count() AS requests
FROM app_logs
WHERE date = today()
GROUP BY service
HAVING requests > 100;

-- 追踪链路查询
SELECT 
    timestamp,
    service,
    message
FROM app_logs
WHERE trace_id = 'abc123'
ORDER BY timestamp;
```

## 3. 监控指标场景

### 3.1 时序数据表设计

```sql
-- 指标数据表
CREATE TABLE metrics
(
    timestamp DateTime,
    date Date DEFAULT toDate(timestamp),
    metric_name LowCardinality(String),
    
    -- 标签维度
    host LowCardinality(String),
    env LowCardinality(String),
    app LowCardinality(String),
    instance String,
    
    -- 指标值
    value Float64,
    
    -- 扩展标签 (Map类型)
    tags Map(String, String)
)
ENGINE = ReplicatedMergeTree(...)
PARTITION BY toYYYYMMDD(date)
ORDER BY (metric_name, host, timestamp)
TTL date + INTERVAL 30 DAY DELETE;
```

### 3.2 降采样配置

```sql
-- 创建物化视图进行降采样
CREATE MATERIALIZED VIEW metrics_hourly
ENGINE = SummingMergeTree()
PARTITION BY toYYYYMM(date)
ORDER BY (metric_name, host, hour)
AS SELECT
    toStartOfHour(timestamp) AS hour,
    toDate(timestamp) AS date,
    metric_name,
    host,
    env,
    app,
    count() AS count,
    sum(value) AS value_sum,
    min(value) AS value_min,
    max(value) AS value_max
FROM metrics
GROUP BY hour, date, metric_name, host, env, app;
```

### 3.3 Prometheus 集成

```yaml
# prometheus.yml
remote_write:
  - url: "http://clickhouse:8123/?query=INSERT%20INTO%20prometheus%20FORMAT%20Prometheus"
    remote_timeout: 30s
    queue_config:
      capacity: 100000
      max_samples_per_send: 10000
```

## 4. 实时分析场景

### 4.1 电商分析架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Events["**事件流**"]
        View["商品浏览"]
        Cart["加入购物车"]
        Order["下单"]
        Pay["支付"]
    end
    
    subgraph Kafka["**Kafka**"]
        Topic["events_topic"]
    end
    
    subgraph CH["**ClickHouse**"]
        KafkaEngine["Kafka引擎表"]
        MV["物化视图"]
        Events_Table["events表"]
        Agg_Table["聚合表"]
    end
    
    subgraph Dashboard["**实时看板**"]
        GMV["GMV实时统计"]
        Funnel["漏斗分析"]
        Trend["趋势分析"]
    end
    
    Events --> Topic
    Topic --> KafkaEngine
    KafkaEngine --> MV
    MV --> Events_Table
    MV --> Agg_Table
    Events_Table --> Dashboard
    Agg_Table --> Dashboard
```

### 4.2 事件表设计

```sql
-- Kafka 引擎表
CREATE TABLE events_kafka
(
    event_type String,
    user_id UInt64,
    item_id UInt64,
    category String,
    price Decimal(10, 2),
    quantity UInt32,
    timestamp DateTime64(3),
    properties String
)
ENGINE = Kafka()
SETTINGS 
    kafka_broker_list = 'kafka:9092',
    kafka_topic_list = 'events',
    kafka_group_name = 'clickhouse',
    kafka_format = 'JSONEachRow';

-- 事件存储表
CREATE TABLE events
(
    event_date Date,
    event_time DateTime64(3),
    event_type LowCardinality(String),
    user_id UInt64,
    item_id UInt64,
    category LowCardinality(String),
    price Decimal(10, 2),
    quantity UInt32,
    properties String
)
ENGINE = ReplicatedMergeTree(...)
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_type, user_id, event_time);

-- 物化视图：实时写入
CREATE MATERIALIZED VIEW events_mv TO events AS
SELECT 
    toDate(timestamp) AS event_date,
    timestamp AS event_time,
    event_type,
    user_id,
    item_id,
    category,
    price,
    quantity,
    properties
FROM events_kafka;

-- 实时聚合表
CREATE MATERIALIZED VIEW gmv_hourly_mv
ENGINE = SummingMergeTree()
ORDER BY (hour, category)
AS SELECT
    toStartOfHour(event_time) AS hour,
    category,
    sum(price * quantity) AS gmv,
    count() AS order_count
FROM events
WHERE event_type = 'order'
GROUP BY hour, category;
```

### 4.3 实时查询

```sql
-- 实时 GMV
SELECT sum(gmv) AS total_gmv
FROM gmv_hourly_mv
WHERE hour >= now() - INTERVAL 1 HOUR;

-- 转化漏斗
SELECT 
    count(DISTINCT IF(event_type = 'view', user_id, NULL)) AS views,
    count(DISTINCT IF(event_type = 'cart', user_id, NULL)) AS carts,
    count(DISTINCT IF(event_type = 'order', user_id, NULL)) AS orders,
    count(DISTINCT IF(event_type = 'pay', user_id, NULL)) AS pays
FROM events
WHERE event_date = today();
```

## 5. 广告分析场景

### 5.1 点击流分析

```sql
-- 点击数据表
CREATE TABLE ad_clicks
(
    click_time DateTime64(3),
    click_date Date DEFAULT toDate(click_time),
    
    -- 广告信息
    campaign_id UInt64,
    ad_group_id UInt64,
    creative_id UInt64,
    
    -- 用户信息
    user_id String,
    device_id String,
    device_type LowCardinality(String),
    os LowCardinality(String),
    browser LowCardinality(String),
    
    -- 地理信息
    country LowCardinality(String),
    region LowCardinality(String),
    city LowCardinality(String),
    
    -- 投放信息
    publisher_id UInt64,
    placement_id UInt64,
    
    -- 费用
    cost Decimal(18, 6),
    
    -- 转化
    is_conversion UInt8 DEFAULT 0,
    conversion_value Decimal(18, 2) DEFAULT 0
)
ENGINE = ReplicatedMergeTree(...)
PARTITION BY toYYYYMM(click_date)
ORDER BY (campaign_id, click_time)
SETTINGS index_granularity = 8192;
```

### 5.2 分析查询

```sql
-- 广告效果分析
SELECT 
    campaign_id,
    count() AS clicks,
    countIf(is_conversion = 1) AS conversions,
    sum(cost) AS total_cost,
    sum(conversion_value) AS total_revenue,
    conversions / clicks AS cvr,
    total_revenue / total_cost AS roi
FROM ad_clicks
WHERE click_date >= today() - 7
GROUP BY campaign_id
ORDER BY total_revenue DESC;

-- 设备分布
SELECT 
    device_type,
    os,
    count() AS clicks,
    uniq(user_id) AS users
FROM ad_clicks
WHERE click_date = today()
GROUP BY device_type, os
ORDER BY clicks DESC;

-- 地域热力图数据
SELECT 
    country,
    region,
    count() AS clicks,
    sum(conversion_value) AS revenue
FROM ad_clicks
WHERE click_date >= today() - 30
GROUP BY country, region;
```

## 6. 物联网场景

### 6.1 传感器数据表

```sql
-- 传感器数据表
CREATE TABLE sensor_data
(
    device_id String,
    sensor_type LowCardinality(String),
    timestamp DateTime64(3),
    date Date DEFAULT toDate(timestamp),
    
    -- 测量值
    value Float64,
    
    -- 设备状态
    battery_level UInt8,
    signal_strength Int8,
    
    -- 位置
    latitude Float64,
    longitude Float64
)
ENGINE = ReplicatedMergeTree(...)
PARTITION BY toYYYYMMDD(date)
ORDER BY (device_id, sensor_type, timestamp)
TTL date + INTERVAL 365 DAY DELETE;

-- 异常检测物化视图
CREATE MATERIALIZED VIEW sensor_anomalies
ENGINE = MergeTree()
ORDER BY (device_id, timestamp)
AS SELECT
    device_id,
    sensor_type,
    timestamp,
    value,
    avg(value) OVER (
        PARTITION BY device_id, sensor_type 
        ORDER BY timestamp 
        ROWS BETWEEN 100 PRECEDING AND 1 PRECEDING
    ) AS avg_value,
    abs(value - avg_value) / avg_value AS deviation
FROM sensor_data
WHERE deviation > 0.5;  -- 偏差超过50%
```

### 6.2 数据聚合

```sql
-- 设备状态汇总
SELECT 
    device_id,
    sensor_type,
    toStartOfMinute(timestamp) AS minute,
    avg(value) AS avg_value,
    min(value) AS min_value,
    max(value) AS max_value,
    count() AS samples
FROM sensor_data
WHERE date = today()
GROUP BY device_id, sensor_type, minute
ORDER BY minute DESC;
```

## 7. 金融分析场景

### 7.1 交易数据表

```sql
-- 交易记录表
CREATE TABLE transactions
(
    transaction_id UUID,
    transaction_time DateTime64(6),
    transaction_date Date DEFAULT toDate(transaction_time),
    
    -- 账户信息
    from_account String,
    to_account String,
    
    -- 金额信息
    amount Decimal(18, 2),
    currency LowCardinality(String),
    
    -- 交易类型
    transaction_type LowCardinality(String),
    channel LowCardinality(String),
    
    -- 风控信息
    risk_score Float32,
    is_fraud UInt8 DEFAULT 0,
    
    -- 设备指纹
    device_fingerprint String,
    ip_address String,
    location_country LowCardinality(String)
)
ENGINE = ReplicatedMergeTree(...)
PARTITION BY toYYYYMM(transaction_date)
ORDER BY (from_account, transaction_time);
```

### 7.2 风控分析

```sql
-- 异常交易检测
SELECT 
    from_account,
    count() AS tx_count,
    sum(amount) AS total_amount,
    uniq(to_account) AS unique_recipients,
    uniq(ip_address) AS unique_ips
FROM transactions
WHERE transaction_time >= now() - INTERVAL 1 HOUR
GROUP BY from_account
HAVING tx_count > 10 OR unique_ips > 5
ORDER BY tx_count DESC;

-- 风险分布
SELECT 
    toStartOfHour(transaction_time) AS hour,
    countIf(risk_score > 0.8) AS high_risk,
    countIf(risk_score BETWEEN 0.5 AND 0.8) AS medium_risk,
    countIf(risk_score < 0.5) AS low_risk
FROM transactions
WHERE transaction_date >= today() - 7
GROUP BY hour
ORDER BY hour;
```

## 8. 最佳实践

### 8.1 表设计原则

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Design["**表设计原则**"]
        D1["**分区键选择**<br/>按时间分区"]
        D2["**主键设计**<br/>低基数列优先"]
        D3["**数据类型**<br/>使用LowCardinality"]
        D4["**压缩编码**<br/>选择合适的CODEC"]
        D5["**TTL设置**<br/>自动清理过期数据"]
    end
```

### 8.2 查询优化

| 优化点 | 建议 |
|--------|------|
| **分区裁剪** | WHERE 条件包含分区键 |
| **主键过滤** | 按主键顺序查询 |
| **投影列** | 只查询需要的列 |
| **预聚合** | 使用物化视图预计算 |
| **采样查询** | 大表使用 SAMPLE |

### 8.3 写入优化

```sql
-- 批量写入配置
SET max_insert_block_size = 1048576;
SET min_insert_block_size_rows = 1000000;
SET min_insert_block_size_bytes = 268435456;

-- 异步插入
SET async_insert = 1;
SET wait_for_async_insert = 0;
SET async_insert_busy_timeout_ms = 200;
```

## 9. 性能基准

### 9.1 典型性能指标

| 场景 | 数据量 | 查询延迟 | 写入速度 |
|------|--------|----------|----------|
| 日志分析 | 10亿行/天 | < 1s | 100万行/s |
| 指标监控 | 100万指标 | < 100ms | 50万点/s |
| 实时分析 | PB级 | < 10s | 500MB/s |

### 9.2 硬件建议

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Hardware["**硬件配置建议**"]
        CPU["**CPU**<br/>32核+"]
        RAM["**内存**<br/>128GB+"]
        SSD["**存储**<br/>NVMe SSD"]
        NET["**网络**<br/>10Gbps"]
    end
```

## 10. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [03_storage_engine.md](03_storage_engine.md) - MergeTree 存储引擎
- [06_ha.md](06_ha.md) - 高可用方案
- [07_network.md](07_network.md) - 网络模型


