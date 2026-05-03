# 主要模块与目录职责

本节从目录结构出发，说明每个模块的“职责边界”和“典型入口文件”。

## 1. 仿真核心（仓库根目录）

- `testcase.py`
  - `TestCase`：FMU 运行时 + BOPTEST API 语义实现（initialize/advance/results/kpi/forecast/scenario/step 等）

## 2. Testcase 数据（/data）

- [`data/data_manager.py`](../../data/data_manager.py)
  - `Data_Manager`：从 FMU `resources/` 加载 `kpis.json/days.json/config.json/*.csv`，并提供按 horizon/index 的插值读取 `get_data()`
- [`data/categories.json`](../../data/categories.json)
  - 数据列名约定与分类（weather/prices/emissions/occupancy/internalGains/setpoints）

## 3. 预测（/forecast）

- [`forecast/forecaster.py`](../../forecast/forecaster.py)
  - `Forecaster`：基于 `Data_Manager.get_data()` 得到确定性 forecast；可叠加误差模型生成不确定性 forecast
- [`forecast/error_emulator.py`](../../forecast/error_emulator.py)
  - 温度/太阳辐照误差模型与滤波

## 4. KPI（/kpis）

- [`kpis/kpi_calculator.py`](../../kpis/kpi_calculator.py)
  - `KPI_Calculator`：根据 `resources/kpis.json` 的 KPI 注解映射计算核心 KPI（tdis/idis/ener/cost/emis/peaks/time_rat）

## 5. 测试用例（/testcases）

- 每个子目录代表一个 testcase（例如 `testcase1/`、`bestest_air/` 等）
- `models/` 下通常包含：
  - `wrapped.fmu`：可运行 FMU
  - `wrapped.mo`：wrapper Modelica（可选）
  - `config.json`、`kpis.json`、`days.json`
  - `Resources/`：边界条件与设定点等 `.csv`（可选）

## 6. 用例封装与解析（/parsing）

- [`parsing/parser.py`](../../parsing/parser.py)
  - `parse_instances()`：解析 SignalExchange block 与 KPI 注解
  - `write_wrapper()`：生成 wrapper Modelica 并导出 FMU
  - `export_fmu()`：导出 FMU + `kpis.json` + 打包 Resources

## 7. BOPTEST-Service（/service）

### 7.1 Web（/service/web/server）

- 入口：[`service/web/server/src/index.js`](../../service/web/server/src/index.js)
- 路由：[`service/web/server/src/routes/boptestRoutes.js`](../../service/web/server/src/routes/boptestRoutes.js)
- Web↔Worker 消息：[`service/web/server/src/lib/messaging.js`](../../service/web/server/src/lib/messaging.js)
- test/testcase 管理：[`service/web/server/src/lib/boptestLib.js`](../../service/web/server/src/lib/boptestLib.js)
- OpenAPI：[`service/web/server/docs/openapi.yaml`](../../service/web/server/docs/openapi.yaml)

### 7.2 Worker（/service/worker）

- Worker 主循环：[`service/worker/worker.py`](../../service/worker/worker.py)
- 关键 job：`boptest_run_test`
  - 入口：[`service/worker/jobs/boptest_run_test/__main__.py`](../../service/worker/jobs/boptest_run_test/__main__.py)
  - 实现：[`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)

### 7.3 Provision（/service/provision）

- 提供批量上传 testcases 的 CLI module：`boptest_submit`（见 [`service/provision/boptest_submit/boptest_submit.py`](../../service/provision/boptest_submit/boptest_submit.py)）

## 8. 示例与测试

- `/examples`
  - Python/Julia 示例控制器，通过 REST API 驱动测试用例运行
- `/testing`
  - Makefile 驱动的测试体系（部分依赖 JModelica/容器环境），见 [`testing/README.md`](../../testing/README.md)
- `/service/test`
  - service 层的 API/WebSocket 测试

## 9. BACnet 接口（/bacnet）

- [`bacnet/BopTestProxy.py`](../../bacnet/BopTestProxy.py)
  - 将 BOPTEST REST API 映射为 BACnet 点；从 `testcases/<name>/models/bacnet.ttl` 生成点表

