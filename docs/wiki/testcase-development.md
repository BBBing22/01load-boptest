# 测试用例（Testcase）开发与封装

本仓库将“可测试的仿真用例”组织在 [`testcases/`](../../testcases) 下，每个 testcase 通常包含：

- `models/`
  - `wrapped.mo` / `wrapped.fmu`：可运行的 FMU（通常为 wrapper 形式）
  - `config.json`：仿真步长、开始时间、warmup、面积等
  - `kpis.json`：KPI 信号映射（由 parser 生成）
  - `days.json`：scenario time_period 键值（由 `data/find_days.py` 等脚本生成）
  - `Resources/`：可选（天气/价格/排放/占用/设定点等 `.csv`）
- `doc/`：用例文档（HTML/README 等）
- `benchmark.py` / `compile_fmu.py` / `generate_data.py`：各 testcase 自带的构建与数据生成脚本（不同用例可能不同）

## 1. 为什么需要 wrapper（SignalExchange Overwrite/Read）

BOPTEST 通过 Modelica SignalExchange blocks 约定可控输入与可读输出：

- `Overwrite` block：对应可写控制输入（以及 `_activate` 信号）
- `Read` block：对应测量输出

parser 会在导出 FMU 时解析这些 blocks 并生成 wrapper 模型，从而把控制接口标准化为 BOPTEST API 约定的输入输出变量命名。

## 2. parser：解析并导出 FMU + kpis.json + Resources

入口文件：[`parsing/parser.py`](../../parsing/parser.py)

### 2.1 `parse_instances(model_path, file_name, tool, algorithm, tolerance)`

目标：编译一个临时 FMU，并解析其变量/参数来识别：

- Overwrite block 实例（输入、单位、描述、上下限）
- Read block 实例（输出、单位、描述）
- KPI annotations（把输出信号映射到 KPI 类型）

返回：

- `instances`：
  - `instances['Overwrite'][instance] = {Unit, Description, Minimum, Maximum}`
  - `instances['Read'][instance] = {Unit, Description, Minimum=None, Maximum=None}`
- `signals`：`{ signal_type: [output_var_name, ...] }`（用于生成 `kpis.json`）

### 2.2 `write_wrapper(model_path, file_name, instances, ...)`

目标：生成 `wrapped.mo` 并导出 `wrapped.fmu`。

行为要点：

- 为每个 Overwrite block 生成两类输入：
  - `RealInput <name>_u`（输入值）
  - `BooleanInput <name>_activate`（激活）
- 为每个 Read/Overwrite block 生成 `RealOutput <name>_y`
- 通过 `mod(<overwrite>(uExt(y=<...>), activate(y=<...>)), ...)` 将 wrapper input 连接到原模型

### 2.3 `export_fmu(model_path, file_name, ...)`

一键导出流程：

1. `parse_instances(...)`
2. `write_wrapper(...)` 导出 FMU
3. 写出 `kpis.json`（signals → json）
4. `Data_Manager().save_data_and_jsons(fmu_path)` 将 Resources 中的 `.csv`、`kpis.json`、`days.json`、`config.json` 打包进 FMU `resources/`

代码位置：[`parsing/parser.py`](../../parsing/parser.py)

## 3. Resources 数据约定与 categories.json

`Data_Manager.save_data_and_jsons()` 和 `load_data_and_jsons()` 都依赖“数据列名约定”来识别可用数据：

- categories 定义：[`data/categories.json`](../../data/categories.json)
- 允许的列名类型：
  - boundary data：例如天气、价格、排放（通常不带 zone_id）
  - zone data：例如设定点/占用/内得热（通常形如 `VarName[zone_id]`）

如果 Resources 的 csv 出现不在约定内的列名：

- 保存到 FMU 时会抛 `KeyError`（避免把无关列写入 testcase 数据）
- 从 FMU 加载时也会抛 `KeyError`（避免 forecast/kpi 过程使用未知变量）

## 4. config.json / days.json / kpis.json 的作用

这些文件都位于 FMU 的 `resources/`，由 `Data_Manager.load_data_and_jsons()` 读入并挂到 `TestCase` 对象：

- `config.json`
  - `name`：testcase 名称
  - `step`：默认通信步长（秒）
  - `start_time` / `warmup_period`：默认初始化参数
  - `area`：建筑面积（KPI 归一化可能用到）
  - 可选 `resource_file_exclusion`：排除某些 resources csv 不加载
- `days.json`
  - key → day index，用于 scenario 的 `time_period`
- `kpis.json`
  - KPI 类型 → 输出点名列表；用于 `KPI_Calculator` 选择并计算对应 KPI

`TestCase` 启动时的读取链路：`TestCase.__init__()` → `Data_Manager.load_data_and_jsons()` → `TestCase.config_json/days_json/kpi_json`（见 [`testcase.py`](../../testcase.py) 与 [`data/data_manager.py`](../../data/data_manager.py)）。

