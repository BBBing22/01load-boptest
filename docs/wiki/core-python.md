# 核心仿真库（Python）

核心仿真运行时集中在 [`testcase.py`](../../testcase.py) 的 `TestCase` 类；它在 worker 中通过 `from boptest.lib.testcase import TestCase` 被使用（镜像构建时会把根目录 `testcase.py` 拷贝进 `/boptest/lib/`，见 [`service/worker/Dockerfile`](../../service/worker/Dockerfile)）。

## 1. TestCase：职责与生命周期

### 1.1 构造与初始化

入口：`TestCase.__init__(fmupath, forecast_uncertainty_params_path)`

关键行为（按执行顺序）：

1. 读取 `version.txt` 设置 `self.version`
2. 检查 FMU 路径存在性并加载 `self.fmupath`
3. 创建 `Data_Manager(testcase=self)` 并调用 `load_data_and_jsons()`
4. 创建 `Forecaster(testcase=self, forecast_uncertainty_params_path=...)`
5. `pyfmi.load_fmu(self.fmupath)`，校验 FMI 版本为 2.0
6. 解析 FMU 的输入/输出变量名
7. 设置默认通信步长：`self.set_step(self.config_json['step'])`
8. 初始化结果存储结构：`self.__initilize_data()`
9. 初始化 KPI 计算器：`self.cal = KPI_Calculator(testcase=self)`
10. 调用 `initialize(config.start_time, config.warmup_period)`
11. 设置默认 scenario：`set_scenario({...})`

与之相关的配置均来自 FMU `resources/config.json`，由 `Data_Manager.load_data_and_jsons()` 读取并挂到 `self.config_json`。

### 1.2 状态与轨迹存储

`TestCase` 会维护两组数据结构：

- “当前值”：
  - `self.y`：当前输出（measurements），包含 `time`
  - `self.u`：当前输入（inputs），包含 `time`
- “轨迹（历史）”：
  - `self.y_store`：测量点时间序列（array）
  - `self.u_store`：输入点时间序列（array）

它们在 `__get_results(res, store=True, store_initial=...)` 中被更新；`advance()` 会将轨迹持续追加，用于后续 `get_results()` 与 KPI 计算。

## 2. TestCase：对外核心方法（与 REST API 对齐）

下面列出与 REST API 直接映射的方法（实现均在 [`testcase.py`](../../testcase.py)）：

### 2.1 `initialize(start_time, warmup_period, end_time=np.inf)`

- 职责：重置 FMU、从 `start_time - warmup_period` 预热到 `start_time`，并重置 KPI 计算器与轨迹存储。
- 关键点：
  - `self.fmu.reset()` + `self.__initilize_data()`
  - `self.initialize_fmu = True` 控制 `pyfmi.simulate_options()['initialize']`
  - warmup 仿真：`__simulation(max(start_time-warmup_period,0), start_time)`
  - `self.cal.initialize()` 重置 KPI 计算器
- 返回：`(status:int, message:str, payload:dict)`，payload 为当前全量状态（inputs+measurements+time）

Worker 映射：`method=initialize` → `Job.initialize()`（见 [`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)）。

### 2.2 `advance(u: dict)`

- 职责：推进一步（`self.step` 秒），并根据输入字典写入 overwrite 与 activate 信号。
- 输入约定（与 README/OpenAPI 一致）：
  - `<input_name>_u`：写入值
  - `<input_name>_activate`：1/0（或 True/False）开启/关闭写入
- 关键点：
  - 验证输入变量必须属于 `self.input_names`
  - 数值与激活信号做类型/范围检查（非 activate 会检查 min/max）
  - 组装 `pyfmi` input object：`(u_list, np.transpose(u_trajectory))`
  - `__simulation(self.start_time, self.final_time, input_object)` 推进
  - `__get_results(..., store=True)` 追加轨迹
  - 若到达 `self.end_time`：标记 `scenario_end=True` 并 `store_results()`

### 2.3 `get_inputs()` / `get_measurements()`

- 返回输入/测量点的元数据（Unit/Description/Min/Max）
- 元数据来自 `_get_var_metadata()` 对 FMU variable 的解析，结果分别存入 `self.inputs_metadata` 与 `self.outputs_metadata`

### 2.4 `get_step()` / `set_step(step)`

- `step` 是“通信步长（秒）”，决定每次 `advance()` 推进的仿真时长

### 2.5 `get_results(point_names, start_time, final_time)`

- 返回指定点名在指定时间窗口内的时间序列
- 数据来源：`self.y_store` / `self.u_store`
- 时间窗口裁剪：
  - 若 `start_time/final_time` 不在 time 序列上，会选择“序列中第一个 >= start_time”与“最后一个 <= final_time”

### 2.6 `get_kpis()`

- 将 scenario 中的 `electricity_price` 映射为 KPI 计算器的 `price_scenario`（Constant/Dynamic/HighlyDynamic）
- 调用：`self.cal.get_core_kpis(price_scenario=...)`
- KPI 细节见 [`kpis/kpi_calculator.py`](../../kpis/kpi_calculator.py) 以及设计文档 [`docs/design/source/core_kpi.rst`](../../docs/design/source/core_kpi.rst)

### 2.7 `get_forecast_points()` / `get_forecast(point_names, horizon, interval)`

- `forecast_points` 来自 `Data_Manager.get_data_metadata()`
- `get_forecast` 内部会：
  - 校验点名在 `self.forecast_names`
  - 若启用 uncertainty（`temperature_uncertainty`/`solar_uncertainty`）限制 horizon ≤ 48h，并提示 interval 最好为 3600
  - 调用 `Forecaster.get_forecast(...)`

### 2.8 `set_scenario(scenario: dict)` / `get_scenario()`

scenario 字段：

- `electricity_price`：`constant|dynamic|highly_dynamic`
- `time_period`：来自 `days.json` 的键；设置后会触发一次 `initialize(...)`（固定 warmup=7 天，测试窗口 14 天）
- `temperature_uncertainty` / `solar_uncertainty`：`low|medium|high`
- `seed`：不确定性采样种子（非负整数）

## 3. Data_Manager：FMU Resources 数据加载与插值

实现：[`data/data_manager.py`](../../data/data_manager.py)

### 3.1 `load_data_and_jsons()`

- 从 FMU zip 的 `resources/` 读取：
  - `kpis.json` → `TestCase.kpi_json`
  - `days.json` → `TestCase.days_json`
  - `config.json` → `TestCase.config_json`
  - 所有 `resources/*.csv`（可通过 `config.json.resource_file_exclusion` 排除）
- 预处理策略：
  - 先探测所有 csv 的最小采样间隔 `sampling`
  - 构造一整年的统一 index（0..31536000 秒）
  - weather 类变量做线性插值，其它离散类变量做前向保持（zeroth order hold）
- 结果挂载到：`TestCase.data`（pandas.DataFrame）

### 3.2 `get_data(horizon, interval, index, variables, category)`

- 支持按 `variables`（显式列）或 `category`（按 `categories.json` 分类前缀）筛选
- 若未提供 `index`：
  - 以 `TestCase.start_time` 为起点构造 `[start, start+horizon]` 的等间隔序列（默认 interval=TestCase.step）
- 支持跨年索引（按 year=31536000 做折返拼接）
- 返回值为字典（列表形式）：`df.reset_index().to_dict('list')`，且包含 `time`

## 4. Forecaster：确定性预测 + 不确定性误差

实现：[`forecast/forecaster.py`](../../forecast/forecaster.py)

- `get_forecast(point_names, horizon, interval, wea_tem_dry_bul, wea_sol_glo_hor, seed, category)`
  - 确定性部分：`Data_Manager.get_data(...)`
  - 不确定性部分：
    - `TDryBul`：AR(1) 温度误差模型（`predict_temperature_error_AR1`）
    - `HGloHor`：AR(1) 太阳辐照误差模型（`predict_solar_error_AR1` + mean_filter + clip）

## 5. KPI_Calculator：KPI 计算（核心 KPI）

实现：[`kpis/kpi_calculator.py`](../../kpis/kpi_calculator.py)

- `get_core_kpis(price_scenario)` 返回核心 KPI：
  - `tdis_tot` / `idis_tot` / `ener_tot` / `cost_tot` / `emis_tot`
  - `pele_tot` / `pgas_tot` / `pdih_tot`
  - `time_rat`（计算耗时比）
- KPI 的“信号映射”来自 FMU `resources/kpis.json`，由 parser 生成（见 [testcase-development.md](./testcase-development.md)）。

