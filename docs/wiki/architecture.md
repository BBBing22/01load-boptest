# 架构总览

本仓库的运行时形态可以理解为“两层”：

- 仿真库（Python）：负责加载 FMU、推进仿真、维护状态与轨迹、计算 KPI、提供 forecast 等。
- 服务化外壳（BOPTEST-Service）：用 Web API + Worker Pool 将仿真库变成可并发、可多租户的服务；并用 Redis/S3 解决跨进程通信与对象持久化。

## 1. 顶层组件（BOPTEST-Service）

本地部署通过 [`docker-compose.yml`](../../docker-compose.yml) 启动以下服务：

- `web`：Node.js/Express Web API（对外暴露 REST 与 WebSocket）
- `worker`：Python Worker（从 Redis jobs 队列取任务，运行具体 job module）
- `redis`：队列（`jobs` list）+ Pub/Sub（`<testid>:request/<testid>:response`）
- `minio`：S3 兼容对象存储（本地开发默认）
- `mc`：MinIO 初始化（建 bucket、设置匿名下载等）
- `provision`：开发/本地用的“预置”容器，用于批量上传 `/testcases` 到对象存储

## 2. 组件交互与数据流

### 2.1 “选择用例并启动 Test”链路

```mermaid
sequenceDiagram
  participant C as Client
  participant W as Web API (Node)
  participant R as Redis
  participant WK as Worker (Python)
  participant S as S3/MinIO
  participant TC as TestCase (pyfmi)

  C->>W: POST /testcases/{id}/select
  W->>R: HSET tests:{testid} status=Queued...
  W->>R: RPUSH jobs {"jobtype":"boptest_run_test","params":{...}}
  WK->>R: BLPOP jobs
  WK->>S: 下载 testcases/.../{id}.fmu
  WK->>TC: new TestCase(fmu_path)
  WK->>R: HSET tests:{testid} status=Running host=...
  W-->>C: { testid }
```

对应实现：

- Web 生成 testid、写入 Redis，并入队：[`service/web/server/src/lib/boptestLib.js`](../../service/web/server/src/lib/boptestLib.js)
- Worker 拉取队列任务：[`service/worker/worker.py`](../../service/worker/worker.py)
- `boptest_run_test` job 负责下载 FMU、创建 `TestCase` 并启动消息循环：[`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)

### 2.2 “高频 advance / 查询”链路（Web → Worker → TestCase）

Web API 对需要 `testid` 的请求（advance/initialize/measurements/inputs/kpi/forecast/results/step/scenario/...）统一走“消息调用”：

- Web 侧发布请求：`redis.publish(<testid>:request, msgpack({requestID, method, params}))`
- Worker 侧订阅 `<testid>:request`，调用对应 handler，再发布 `<testid>:response`

```mermaid
sequenceDiagram
  participant C as Client
  participant W as Web API
  participant R as Redis Pub/Sub
  participant J as Job(boptest_run_test)
  participant TC as TestCase

  C->>W: POST /advance/{testid}
  W->>R: publish {method:"advance", params:{...}}
  J->>R: subscribe & receive
  J->>TC: tc.advance(params)
  TC-->>J: (status,message,payload)
  J->>R: publish response {payload:{status,message,payload}}
  W-->>C: {status,message,payload}
```

对应实现：

- Web 消息调用：[`service/web/server/src/lib/messaging.js`](../../service/web/server/src/lib/messaging.js)
- Worker Job 消息循环与方法映射：[`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)
- 仿真核心：[`testcase.py`](../../testcase.py)

### 2.3 Results 的“大 payload”优化（S3 指针）

`PUT /results/{testid}` 可能返回较大时间序列数据；为避免 Redis Pub/Sub 传输过大 payload，Worker 将 msgpack 结果写入对象存储并返回指针：

- 小 payload：直接在 Redis response 里返回
- 大 payload：写入 `results/<testid>/<uuid>.msgpack`，返回 `{storage:"s3", bucket, key}`
- Web 收到指针后从 S3 拉取 msgpack 并解包，最后将真实 payload 返回给 client

对应实现：

- Worker 持久化与阈值控制：[`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)
- Web 侧取回并解包：[`service/web/server/src/routes/boptestRoutes.js`](../../service/web/server/src/routes/boptestRoutes.js)
- 对象存储约定与目录结构：[`service/docs/object_storage.md`](../../service/docs/object_storage.md)

## 3. 仿真库内部依赖（Python）

`TestCase` 是仿真库的核心聚合点：

- `Data_Manager`：从 FMU `resources/` 加载数据与配置，并提供可按 horizon/index 插值的 `get_data()`。
- `Forecaster`：基于 `Data_Manager.get_data()` 得到确定性预测，并可叠加随机误差模型（温度/太阳辐照）。
- `KPI_Calculator`：根据 `kpis.json` 中的 KPI 注解映射，从 `TestCase` 存储的轨迹与 `Data_Manager` 的边界条件数据中计算 KPI。

```mermaid
flowchart LR
  TC[TestCase] --> DM[Data_Manager]
  TC --> FC[Forecaster]
  TC --> KC[KPI_Calculator]
  DM -->|reads| FMU[(FMU resources/*.csv, kpis.json, days.json, config.json)]
  FC --> DM
  KC --> DM
  KC -->|uses stored trajectories| TC
```

详细到函数级说明见 [core-python.md](./core-python.md)。

