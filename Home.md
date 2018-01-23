### 签到表
| 字段 | 值 | 释义 |
| --- | --- | --- |
| ID | | |
| 类型 | watcher, tester, cleaner | |
| 4/6 | 4, 6, 10 | tester 支持的网络类型 |
| 名字 | host-name | |
| 时间 | | |

### 节点表
| 字段 | 值 | 释义 |
| --- | --- | --- |
| ID | | |
| 地址4 | 0.0.0.0 | |
| 地址6 | fe80:: | |
| ss4json | { "server": "ss.org", "server_port": 8388, "password": "passwd", "method": "aes-128-gcm" } | |
| ss6json | { "server": "ss6.org", "server_port": 8388, "password": "passwd", "method": "aes-128-gcm" } | |
| vps相关信息 | | 服务商，实例ID等等 |
| dns相关信息 | | |

**节点状态（经理维护）**

| 字段 | 值 | 释义 |
| --- | --- | --- |
| CN | Passing, Failing | watcher |
| ss4 | Passing, Failing | tester, v4 |
| ss6 | Passing, Failing | tester, v6 |
| cleaning | 1, 0 | isCleaning |

### 任务表
| 字段 | 值 | 释义 |
| --- | --- | --- |
| ID | | |
| 主调任务 | ID | 上级任务，一般是经理或清洁工 |
| 类型 | manager, watcher, tester, cleaner | |
| 节点 | 0 为用户任务 | 适用于类型为 watcher, tester, cleaner 的任务 |
| 4/6 | 4, 6 | 适用于 tester |
| 状态 | Queuing, Pending, Passing, Failing | watcher |
| | Queuing, Starting, Running, Passing, Failing | tester |
| | Queuing, Running, TimeLimitExceeded, Failing, Passing | manager |
| | Queuing, Cleaning, Watching(Times)?, Installing, Testing, Passing, Exception | cleaner |
| 员工 | host-name | |
| 日志 | | |
| 创建时间 | | |
| 更新时间 | | |
| server-name | | 适用于用户 watcher 任务 |
| ssjson | | 适用于用户 tester 任务 |
