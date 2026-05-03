# 运行与部署

本仓库最常见的运行方式是“本地 Docker Compose 一键启动 BOPTEST-Service”，并通过 REST API 与测试用例交互。

## 1. 本地快速启动（Docker / Podman）

根目录 [`README.md`](../../README.md) 给出推荐命令：

```bash
docker compose up web worker provision
```

停止推荐使用（避免残留状态影响下次启动）：

```bash
docker compose down
```

### 1.1 端口与访问地址

- Web API：`http://127.0.0.1:8000`
- Swagger UI：`http://127.0.0.1:8000/docs`
- OpenAPI YAML：`http://127.0.0.1:8000/openapi.yaml`

Web 服务入口逻辑见 [`service/web/server/src/index.js`](../../service/web/server/src/index.js)。

### 1.2 并发（多 Worker）

需要同时运行多个 test 时，按 README 建议对 worker 做水平扩展：

```bash
docker compose up --scale worker=3 web worker provision
```

## 2. Compose 服务说明

Compose 文件：[`docker-compose.yml`](../../docker-compose.yml)

- `web`（Node.js/Express）
  - 负责 REST API、Swagger、以及通过 Redis Pub/Sub 调用 worker
  - 依赖 `redis`、`worker`、`mc`
- `worker`（Python + pyfmi）
  - 从 Redis `jobs` 队列取 job，启动仿真并通过 Pub/Sub 响应 API 请求
  - 依赖 `redis`、`mc`
- `provision`（Python）
  - 用于批量上传本仓库 `/testcases` 下的测试用例到对象存储（默认共享命名空间）
  - 容器入口：`python3 -m boptest_submit --shared --path ./testcases/`（见 [`service/provision/Dockerfile`](../../service/provision/Dockerfile)）
- `minio` / `mc`
  - 本地 S3 兼容对象存储及其初始化脚本

## 3. 环境变量（.env）

默认配置见根目录 [`.env`](../../.env)，常用项：

- `BOPTEST_SERVER`：web 容器内部地址（例如 `http://web:8000`）；Web 也用它推导对外端口
- `BOPTEST_REDIS_HOST`：Redis host（默认 `redis`）
- `BOPTEST_INTERNAL_S3_URL` / `BOPTEST_PUBLIC_S3_URL` / `BOPTEST_S3_BUCKET`：对象存储配置
- `BOPTEST_TIMEOUT`：worker 空闲超时（秒），超时会自动终止 test 释放 worker
- `BOPTEST_MESSAGE_TIMEOUT`：Web 等待 worker 响应的超时（毫秒），逻辑见 [`service/web/server/src/lib/messaging.js`](../../service/web/server/src/lib/messaging.js)

安全提示：`.env` 中的 `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` 为示例值，生产环境应使用安全的密钥管理方式。

## 4. 容器构建要点（依赖与运行时）

### 4.1 Worker 容器（pyfmi + Spawn）

Worker Dockerfile：[`service/worker/Dockerfile`](../../service/worker/Dockerfile)

- 基于 Ubuntu 20.04
- 安装 Spawn 二进制（FMU 运行依赖之一）
- 安装 Miniconda 并创建 `pyfmi3` 环境，安装 `pyfmi=2.14`
- 安装 Python requirements：[`service/worker/requirements/production.txt`](../../service/worker/requirements/production.txt)
- 将仓库内的 `testcase.py`、`data/`、`forecast/`、`kpis/` 拷贝进镜像并以 `boptest.*` 形式导入

### 4.2 Web 容器（Node/Express）

Web Dockerfile：[`service/web/Dockerfile`](../../service/web/Dockerfile)

- Node 16
- `npm install && npm run build && npm start`

## 5. 最小闭环（API 调用顺序）

1. 选择测试用例并获取 `testid`：
   - `POST /testcases/{testcase}/select`
2. 初始化：
   - `PUT /initialize/{testid}` body: `{ "start_time": <sec>, "warmup_period": <sec> }`
3. 反复推进并读取测量：
   - `POST /advance/{testid}` body: `{ "<input>_u": <val>, "<input>_activate": 1|0, ... }`
4. 获取 KPI / results / forecast：
   - `GET /kpi/{testid}`
   - `PUT /results/{testid}`
   - `PUT /forecast/{testid}`
5. 停止（释放 worker）：
   - `PUT /stop/{testid}`

API 的完整定义见 OpenAPI：[`service/web/server/docs/openapi.yaml`](../../service/web/server/docs/openapi.yaml)。

