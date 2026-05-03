# 依赖关系（外部依赖 + 内部模块依赖）

## 1. 外部依赖（按运行时划分）

### 1.1 Worker / 仿真运行时（Python）

Worker 镜像会创建 conda 环境并安装 `pyfmi`（见 [`service/worker/Dockerfile`](../../service/worker/Dockerfile)），并通过 pip 安装 requirements（见 [`service/worker/requirements/production.txt`](../../service/worker/requirements/production.txt)）：

- FMU 运行：
  - `pyfmi`（FMU 加载与仿真推进）
  - Spawn（二进制工具，Dockerfile 里安装）
- Worker/服务化：
  - `redis`（读取 jobs 队列、Pub/Sub 通信）
  - `boto3` / `botocore`（对象存储：下载 testcase、上传 results/tests artifacts）
  - `msgpack`（Worker ↔ Web 消息序列化）
  - `kubernetes`（可选：K8s 环境下写 pod-deletion-cost 注解）
- 仿真库（TestCase/Data/Forecast/KPI）：
  - `numpy` / `pandas`
  - `requests`（向 dashboard 发送结果等）

### 1.2 Web API（Node.js）

Web 的依赖定义在 [`service/web/server/package.json`](../../service/web/server/package.json)。其中与核心链路相关的依赖包括：

- `express` / `express-validator`：路由与参数校验
- `redis`（node-redis）：Pub/Sub 与元数据读写（见 [`service/web/server/src/redis.js`](../../service/web/server/src/redis.js)）
- `aws-sdk`：S3/MinIO 访问（见 [`service/web/server/src/s3.js`](../../service/web/server/src/s3.js)）
- `msgpackr`：解包 worker 写入 S3 的 `.msgpack` results
- `swagger-ui-express` / `yamljs`：Swagger 与 OpenAPI YAML
- `ws`：WebSocket（`/ws`）

### 1.3 Provision（Python）

Provision 容器用于上传 testcases：

- `requests` / `requests_toolbelt`

入口定义在 [`service/provision/Dockerfile`](../../service/provision/Dockerfile)。

### 1.4 BACnet 接口（可选）

BACnet Proxy 位于 [`bacnet/`](../../bacnet)：

- `BACpypes`（BACnet 协议栈）
- `rdflib`（解析 `bacnet.ttl` 以生成 BACnet 点）
- `requests`（调用 BOPTEST REST API）

主入口：[`bacnet/BopTestProxy.py`](../../bacnet/BopTestProxy.py)。

## 2. 内部模块依赖（代码层）

### 2.1 Python 仿真库内部依赖

核心依赖关系（见 [`testcase.py`](../../testcase.py)）：

- `TestCase` 依赖：
  - `Data_Manager`（[`data/data_manager.py`](../../data/data_manager.py)）
  - `Forecaster`（[`forecast/forecaster.py`](../../forecast/forecaster.py)）
  - `KPI_Calculator`（[`kpis/kpi_calculator.py`](../../kpis/kpi_calculator.py)）
  - `pyfmi.load_fmu`

`Forecaster` 依赖：

- `error_emulator`（[`forecast/error_emulator.py`](../../forecast/error_emulator.py)）
- `Data_Manager.get_data()`

`KPI_Calculator` 依赖：

- `TestCase.kpi_json`（来自 FMU resources/kpis.json）
- `TestCase.y_store/u_store`（仿真轨迹）
- `Data_Manager.get_data()`（设定点/价格/排放等边界条件）

### 2.2 BOPTEST-Service 内部依赖

Web（Node）：

- `routes/boptestRoutes.js` 依赖：
  - `lib/boptestLib.js`（testcase/test 管理、入队与 stop）
  - `lib/messaging.js`（Web↔Worker 消息调用）
  - `redis.js` / `s3.js`

Worker（Python）：

- `service/worker/worker.py` 负责：
  - `BLPOP jobs` 拉取 job 并 `python -m <jobtype> <json>` 启动 job module
- `service/worker/jobs/boptest_run_test/job.py` 负责：
  - S3 下载 FMU
  - new `TestCase`
  - 订阅 `<testid>:request` 并执行 method handlers
  - results 大 payload 持久化与 tests 工作目录归档上传

Redis 与对象存储的职责边界可参考：

- [`service/docs/redis.md`](../../service/docs/redis.md)
- [`service/docs/object_storage.md`](../../service/docs/object_storage.md)

