# ClickHouse 备份原理详解

## 1. 备份概述

ClickHouse 提供了完整的备份和恢复机制，支持全量备份、增量备份，以及多种存储后端。

### 1.1 备份特性

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Features["**备份特性**"]
        F1["**全量备份**<br/>完整数据快照"]
        F2["**增量备份**<br/>只备份变化"]
        F3["**分布式备份**<br/>集群协调"]
        F4["**多存储后端**<br/>本地/S3/Azure"]
        F5["**压缩支持**<br/>减少存储空间"]
        F6["**一致性保证**<br/>原子性备份"]
    end
```

### 1.2 源码位置

| 文件 | 功能 |
|------|------|
| `src/Backups/BackupsWorker.h/cpp` | 备份工作管理器 |
| `src/Backups/BackupImpl.cpp` | 备份实现 |
| `src/Backups/BackupEntriesCollector.cpp` | 备份条目收集 |
| `src/Backups/RestorerFromBackup.cpp` | 恢复实现 |
| `src/Backups/BackupCoordinationOnCluster.cpp` | 集群协调 |

## 2. 备份架构

### 2.1 整体架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
graph TB
    subgraph Client["**客户端**"]
        Cmd["BACKUP/RESTORE 命令"]
    end
    
    subgraph BackupSystem["**备份系统**"]
        Worker["**BackupsWorker**<br/>任务调度"]
        Collector["**BackupEntriesCollector**<br/>数据收集"]
        Coordinator["**BackupCoordination**<br/>分布式协调"]
        Writer["**BackupImpl**<br/>数据写入"]
    end
    
    subgraph Storage["**存储后端**"]
        Disk["**Disk**<br/>本地磁盘"]
        S3["**S3**<br/>对象存储"]
        Azure["**Azure Blob**"]
        HDFS["**HDFS**"]
    end
    
    Cmd --> Worker
    Worker --> Collector
    Worker --> Coordinator
    Collector --> Writer
    Writer --> Storage
```

### 2.2 备份文件结构

```
backup_name/
├── .backup                    # 备份元数据
├── metadata/                  # 表和数据库元数据
│   ├── database1/
│   │   ├── table1.sql        # 建表语句
│   │   └── table2.sql
│   └── database2/
├── data/                      # 数据文件
│   ├── database1/
│   │   ├── table1/
│   │   │   ├── all_1_1_0/    # Part目录
│   │   │   │   ├── data.bin
│   │   │   │   └── ...
│   │   │   └── all_2_2_0/
│   │   └── table2/
│   └── database2/
└── access/                    # 权限信息（可选）
    ├── users.txt
    └── roles.txt
```

## 3. 备份流程

### 3.1 BACKUP 命令执行流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant C as **Client**
    participant I as **Interpreter**
    participant W as **BackupsWorker**
    participant Col as **Collector**
    participant B as **BackupImpl**
    participant S as **Storage**
    
    C->>I: BACKUP TABLE ... TO ...
    I->>W: startMakingBackup()
    W->>Col: 收集备份条目
    Col->>Col: 遍历表和分区
    Col->>Col: 收集Part信息
    Col-->>W: BackupEntries
    W->>B: 打开备份文件
    W->>B: writeBackupEntries()
    B->>S: 写入数据
    B->>B: 写入元数据
    B->>B: 写入校验和
    B-->>C: 备份完成
```

### 3.2 增量备份原理

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Incremental["**增量备份**"]
        Full["**Full Backup**<br/>基础全量备份"]
        Inc1["**Incremental 1**<br/>变化的Parts"]
        Inc2["**Incremental 2**<br/>变化的Parts"]
        Inc3["**Incremental 3**<br/>变化的Parts"]
    end
    
    Full --> Inc1
    Inc1 --> Inc2
    Inc2 --> Inc3
    
    subgraph Logic["**增量逻辑**"]
        Compare["对比Part校验和"]
        Skip["跳过相同的Part"]
        Copy["只复制新/修改的Part"]
    end
```

## 4. 备份命令语法

### 4.1 BACKUP 语法

```sql
-- 基本备份
BACKUP TABLE database.table TO Disk('backups', 'backup_name');

-- 备份多个表
BACKUP TABLE db1.t1, db1.t2, db2.t3 
TO Disk('backups', 'multi_table_backup');

-- 备份整个数据库
BACKUP DATABASE my_database 
TO Disk('backups', 'db_backup');

-- 备份所有数据库
BACKUP ALL 
TO Disk('backups', 'full_backup');

-- 增量备份
BACKUP TABLE my_table 
TO Disk('backups', 'incremental_backup') 
SETTINGS base_backup = Disk('backups', 'base_backup');

-- 备份到S3
BACKUP TABLE my_table 
TO S3('https://bucket.s3.amazonaws.com/backup/', 'access_key', 'secret_key');

-- 异步备份
BACKUP TABLE my_table 
TO Disk('backups', 'async_backup') 
ASYNC;

-- 分区备份
BACKUP TABLE my_table PARTITIONS '2024-01', '2024-02'
TO Disk('backups', 'partition_backup');
```

### 4.2 RESTORE 语法

```sql
-- 基本恢复
RESTORE TABLE database.table FROM Disk('backups', 'backup_name');

-- 恢复到新名称
RESTORE TABLE old_table AS new_table 
FROM Disk('backups', 'backup_name');

-- 恢复整个数据库
RESTORE DATABASE my_database 
FROM Disk('backups', 'db_backup');

-- 恢复所有
RESTORE ALL FROM Disk('backups', 'full_backup');

-- 恢复指定分区
RESTORE TABLE my_table PARTITIONS '2024-01'
FROM Disk('backups', 'backup_name');

-- 异步恢复
RESTORE TABLE my_table 
FROM Disk('backups', 'backup_name') 
ASYNC;
```

## 5. 备份设置

### 5.1 主要设置项

| 设置 | 说明 | 默认值 |
|------|------|--------|
| `base_backup` | 增量备份的基础 | - |
| `compression_method` | 压缩方法 | lz4 |
| `compression_level` | 压缩级别 | 3 |
| `password` | 备份加密密码 | - |
| `structure_only` | 只备份结构 | false |
| `async` | 异步执行 | false |
| `id` | 备份ID | 自动生成 |
| `allow_concurrent_backup` | 允许并发备份 | 依配置 |

### 5.2 配置示例

```sql
-- 带压缩的备份
BACKUP TABLE my_table 
TO Disk('backups', 'compressed_backup')
SETTINGS 
    compression_method = 'zstd',
    compression_level = 5;

-- 加密备份
BACKUP TABLE my_table 
TO Disk('backups', 'encrypted_backup')
SETTINGS password = 'my_secret_password';

-- 只备份结构
BACKUP TABLE my_table 
TO Disk('backups', 'schema_only')
SETTINGS structure_only = 1;
```

## 6. 分布式备份

### 6.1 集群备份架构

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9', 'secondaryColor': '#FFF4E6'}}}%%
graph TB
    subgraph Cluster["**ClickHouse 集群**"]
        subgraph Shard1["**Shard 1**"]
            R1A["Replica 1A"]
            R1B["Replica 1B"]
        end
        subgraph Shard2["**Shard 2**"]
            R2A["Replica 2A"]
            R2B["Replica 2B"]
        end
    end
    
    subgraph Coordination["**备份协调**"]
        ZK["**ZooKeeper**<br/>协调节点"]
        Coord["**BackupCoordination**<br/>状态同步"]
    end
    
    subgraph Backup["**备份存储**"]
        S3["**S3**<br/>共享存储"]
    end
    
    R1A --> Coord
    R1B --> Coord
    R2A --> Coord
    R2B --> Coord
    
    Coord --> ZK
    
    R1A --> S3
    R2A --> S3
```

### 6.2 ON CLUSTER 备份

```sql
-- 在集群上执行备份
BACKUP TABLE my_table ON CLUSTER 'my_cluster'
TO S3('s3://bucket/cluster_backup/', ...)
SETTINGS coordination_wait_timeout = 120;

-- 分布式恢复
RESTORE TABLE my_table ON CLUSTER 'my_cluster'
FROM S3('s3://bucket/cluster_backup/', ...);
```

### 6.3 协调流程

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
sequenceDiagram
    participant Init as **发起节点**
    participant ZK as **ZooKeeper**
    participant N1 as **Node 1**
    participant N2 as **Node 2**
    participant S3 as **S3**
    
    Init->>ZK: 创建备份任务节点
    Init->>N1: 发送备份命令
    Init->>N2: 发送备份命令
    
    N1->>ZK: 报告准备就绪
    N2->>ZK: 报告准备就绪
    
    Note over ZK: 所有节点就绪
    
    N1->>N1: 收集本地数据
    N2->>N2: 收集本地数据
    
    N1->>ZK: 报告文件信息
    N2->>ZK: 报告文件信息
    
    Note over ZK: 协调去重
    
    N1->>S3: 写入数据
    N2->>S3: 写入数据
    
    N1->>ZK: 报告完成
    N2->>ZK: 报告完成
    
    ZK-->>Init: 备份完成
```

## 7. 备份存储后端

### 7.1 支持的存储类型

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph TB
    subgraph Backends["**备份存储后端**"]
        Disk["**Disk**<br/>本地/网络磁盘"]
        S3["**S3**<br/>AWS S3兼容"]
        Azure["**AzureBlobStorage**<br/>Azure Blob"]
        File["**File**<br/>本地文件路径"]
    end
```

### 7.2 配置磁盘

```xml
<!-- config.xml -->
<storage_configuration>
    <disks>
        <backups>
            <type>local</type>
            <path>/var/lib/clickhouse/backups/</path>
        </backups>
        <s3_backup>
            <type>s3</type>
            <endpoint>https://s3.amazonaws.com/my-bucket/backups/</endpoint>
            <access_key_id>xxx</access_key_id>
            <secret_access_key>xxx</secret_access_key>
        </s3_backup>
    </disks>
</storage_configuration>

<backups>
    <allowed_disk>backups</allowed_disk>
    <allowed_disk>s3_backup</allowed_disk>
</backups>
```

## 8. 备份监控

### 8.1 系统表

```sql
-- 查看备份/恢复操作
SELECT 
    id,
    name,
    status,
    error,
    start_time,
    end_time,
    num_files,
    total_size,
    num_entries,
    uncompressed_size,
    compressed_size
FROM system.backups
ORDER BY start_time DESC;
```

### 8.2 状态说明

| 状态 | 说明 |
|------|------|
| `CREATING_BACKUP` | 正在创建备份 |
| `BACKUP_CREATED` | 备份创建完成 |
| `BACKUP_FAILED` | 备份失败 |
| `RESTORING` | 正在恢复 |
| `RESTORED` | 恢复完成 |
| `RESTORE_FAILED` | 恢复失败 |
| `CANCELLED` | 已取消 |

### 8.3 取消备份

```sql
-- 取消正在进行的备份
KILL BACKUP id = 'backup-uuid';

-- 或通过查询ID取消
SELECT id FROM system.backups WHERE status = 'CREATING_BACKUP';
KILL BACKUP id = '<id>';
```

## 9. 最佳实践

### 9.1 备份策略建议

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'fontSize': '14px', 'fontFamily': 'arial', 'primaryColor': '#E8F4FD', 'primaryTextColor': '#1a1a1a', 'primaryBorderColor': '#4A90D9', 'lineColor': '#4A90D9'}}}%%
graph LR
    subgraph Strategy["**备份策略**"]
        Full["**每周全量备份**"]
        Daily["**每日增量备份**"]
        Hourly["**关键表小时增量**"]
    end
    
    Full --> Daily
    Daily --> Hourly
    
    subgraph Retention["**保留策略**"]
        R1["全量备份: 4周"]
        R2["增量备份: 7天"]
        R3["小时备份: 24小时"]
    end
```

### 9.2 脚本示例

```bash
#!/bin/bash
# 每日增量备份脚本

DATE=$(date +%Y%m%d)
BASE_BACKUP="full_backup_weekly"
BACKUP_NAME="incremental_${DATE}"

clickhouse-client --query "
BACKUP DATABASE production 
TO Disk('backups', '${BACKUP_NAME}')
SETTINGS 
    base_backup = Disk('backups', '${BASE_BACKUP}'),
    compression_method = 'zstd'
"

# 检查备份状态
clickhouse-client --query "
SELECT status, error 
FROM system.backups 
WHERE name = '${BACKUP_NAME}'
"
```

### 9.3 恢复测试

```sql
-- 定期测试恢复到临时表
RESTORE TABLE production.important_table AS test_db.restore_test
FROM Disk('backups', 'latest_backup');

-- 验证数据
SELECT count() FROM test_db.restore_test;

-- 清理测试数据
DROP TABLE test_db.restore_test;
```

## 10. 传统备份方式

### 10.1 FREEZE 命令

```sql
-- 冻结表分区（创建硬链接快照）
ALTER TABLE my_table FREEZE;

-- 冻结指定分区
ALTER TABLE my_table FREEZE PARTITION '2024-01';

-- 数据位于 /var/lib/clickhouse/shadow/ 目录
```

### 10.2 文件系统备份

```bash
# 使用 clickhouse-copier
clickhouse-copier --config config.xml --task-path /task1

# 使用 rsync（需要停服或 FREEZE）
rsync -av /var/lib/clickhouse/shadow/ /backup/

# 恢复
rsync -av /backup/ /var/lib/clickhouse/data/
chown -R clickhouse:clickhouse /var/lib/clickhouse/data/
```

## 11. 相关文档

- [01_overview.md](01_overview.md) - 总体架构概述
- [04_replication.md](04_replication.md) - 复制原理
- [06_ha.md](06_ha.md) - 高可用方案
- [09_logging_recovery.md](09_logging_recovery.md) - 日志与恢复


