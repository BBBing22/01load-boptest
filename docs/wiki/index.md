# BOPTEST Code Wiki

本 Wiki 以代码为中心梳理本仓库的架构、模块职责、关键类/函数、依赖与运行方式，帮助你快速定位入口与核心链路。

## 1. 项目概览

BOPTEST（Building Optimization Performance Tests）是用于“控制策略基准测试”的仿真框架：将建筑仿真测试用例封装为 FMU（Functional Mock-up Unit），并通过统一的 REST API 暴露“选择用例、初始化、推进（advance）、读取测量、写入控制输入、获取 KPI/forecast/results”等能力。

本仓库同时包含：

- 本地/单机部署所需的容器化服务栈（Web API + Worker + Redis + S3/MinIO + Provision）
- 核心仿真运行时（`TestCase`）及其配套模块（数据、预测、KPI）
- 测试用例（`/testcases`）与模型封装/解析脚本（`/parsing`）
- 示例控制器与测试脚本（`/examples`、`/testing`、`/service/test`）

## 2. 推荐阅读顺序（从“能跑”到“能改”）

- 本地运行与服务栈：见 [runtime.md](./runtime.md)
- 架构总览与数据流：见 [architecture.md](./architecture.md)
- 目录与模块职责：见 [modules.md](./modules.md)
- REST API 与服务端实现映射：见 [api.md](./api.md)
- 核心仿真运行时（Python）：见 [core-python.md](./core-python.md)
- 测试用例开发（FMU 封装、Resources 数据约定）：见 [testcase-development.md](./testcase-development.md)
- 依赖清单与内部依赖关系：见 [dependencies.md](./dependencies.md)

## 3. 关键入口（快速定位）

- 本地启动（Docker Compose）：[`docker-compose.yml`](../../docker-compose.yml)，以及根目录 [`README.md`](../../README.md)
- Web API 入口（Node/Express）：[`service/web/server/src/index.js`](../../service/web/server/src/index.js)
- API 路由定义：[`service/web/server/src/routes/boptestRoutes.js`](../../service/web/server/src/routes/boptestRoutes.js)
- 消息/请求转发（Web → Worker）：[`service/web/server/src/lib/messaging.js`](../../service/web/server/src/lib/messaging.js)
- Worker 主循环（Redis jobs 队列）：[`service/worker/worker.py`](../../service/worker/worker.py)
- “运行一个 Test” 的 Worker Job：[`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)
- 核心仿真类（FMU runtime）：[`testcase.py`](../../testcase.py)
- 预测/数据/KPI：[`forecast/forecaster.py`](../../forecast/forecaster.py)，[`data/data_manager.py`](../../data/data_manager.py)，[`kpis/kpi_calculator.py`](../../kpis/kpi_calculator.py)
- OpenAPI：[`service/web/server/docs/openapi.yaml`](../../service/web/server/docs/openapi.yaml)

## 4. 名词速查

- FMU：封装后的仿真模型（FMI 2.0），由 `pyfmi` 加载并推进。
- Testcase：一个可运行的测试用例（通常对应一个 FMU + Resources 数据 + 配置）。
- testid：一次测试运行实例 ID（Web 生成 UUID，Worker/Redis/S3 均以此为主键组织数据）。
- Resources：FMU 内 `resources/` 目录，存放 `kpis.json`、`days.json`、`config.json` 及若干 `.csv`（天气、价格、排放、占用、设定点等）。
