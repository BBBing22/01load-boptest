# REST API 与服务端实现映射

本仓库的 REST API 以 [`service/web/server/docs/openapi.yaml`](../../service/web/server/docs/openapi.yaml) 为权威来源；Web 侧用 Express 实现并将“需要 testid 的请求”统一转发到 worker（Redis Pub/Sub）。

## 1. Web 入口与通用中间件

- Web 入口：[`service/web/server/src/index.js`](../../service/web/server/src/index.js)
  - 监听端口：`SERVER_PORT = process.env.BOPTEST_SERVER.split(':')[2]`
  - JSON 解析特殊处理：为兼容 body 中的 `Infinity/-Infinity`，使用 `express.raw()` + 手工替换后 `JSON.parse`
  - 挂载路由：`app.use('/', boptestRoutes)`
  - Swagger：`/docs`，OpenAPI：`/openapi.yaml`

## 2. 路由分组与鉴权

路由定义集中在：[`service/web/server/src/routes/boptestRoutes.js`](../../service/web/server/src/routes/boptestRoutes.js)

鉴权/身份识别中间件：[`service/web/server/src/routes/middleware.js`](../../service/web/server/src/routes/middleware.js)

- `identify`：若携带 `Authorization` header：
  - 测试模式（`BOPTEST_USE_TEST_USERS=true`）：用 `.env` 中的测试账号 key 直接构造 `req.account`
  - 非测试模式：向 `BOPTEST_DASHBOARD_SERVER/api/accounts/info` 查询并填充 `req.account`
- `requireSuperUser`：需要 `req.account.privileged`
- `requireUser`：需要 `req.params.userName === req.account.name`

`testid` 校验：[`service/web/server/src/routes/validators.js`](../../service/web/server/src/routes/validators.js)（调用 `boptestLib.isTest()` 查 Redis）

## 3. “测试用例管理”相关 API

由 `boptestLib` + S3 共同支撑：

- 生成上传用的预签名表单（S3 presigned POST）
  - `GET /testcases/:testcaseID/post-form`
  - `GET /testcases/:testcaseNamespace/:testcaseID/post-form`
  - `GET /users/:userName/testcases/:testcaseID/post-form`
  - 实现：`boptestLib.getTestcasePostForm()`（见 [`service/web/server/src/lib/boptestLib.js`](../../service/web/server/src/lib/boptestLib.js)）
- 列出测试用例（按命名空间或用户）
  - `GET /testcases`
  - `GET /testcases/:testcaseNamespace`
  - `GET /users/:userName/testcases`
  - 实现：`boptestLib.getTestcases()`（S3 `listObjectsV2`）
- 删除测试用例
  - `DELETE /testcases/:testcaseID`
  - `DELETE /testcases/:testcaseNamespace/:testcaseID`
  - `DELETE /users/:userName/testcases/:testcaseID`
  - 实现：`boptestLib.deleteTestcase()`（S3 `deleteObject`）

对象存储 key 约定详见：[`service/docs/object_storage.md`](../../service/docs/object_storage.md)

## 4. “选择并启动 test”相关 API

- `POST /testcases/:testcaseID/select-?:async?`（以及 namespace/user 变体）
  - Web 生成 `testid`，在 Redis `tests:{testid}` 写入 `Queued` 元数据
  - 向 Redis list `jobs` 入队 `jobtype=boptest_run_test`
  - 若非 async：轮询 Redis 等待 `status=Running`，超时则 stop
  - 实现：`boptestLib.select()`（见 [`service/web/server/src/lib/boptestLib.js`](../../service/web/server/src/lib/boptestLib.js)）

## 5. “与运行中的 test 交互”的通用模式

这些 API 都会调用：

- Web → Worker：`messaging.callWorkerMethod(testid, method, params)`（见 [`service/web/server/src/lib/messaging.js`](../../service/web/server/src/lib/messaging.js)）
- Worker job 侧根据 `method` 分派到 `TestCase` 对应方法（见 [`service/worker/jobs/boptest_run_test/job.py`](../../service/worker/jobs/boptest_run_test/job.py)）

核心路由：

- 推进：`POST /advance/:testid` → `method=advance`
- 初始化：`PUT /initialize/:testid` → `method=initialize`
- 输入/测量元数据：`GET /inputs/:testid`、`GET /measurements/:testid`
- 结果查询：`PUT /results/:testid` → `method=get_results`
- KPI：`GET /kpi/:testid` → `method=get_kpis`
- forecast：`PUT /forecast/:testid`、`GET /forecast_points/:testid`
- 步长：`GET /step/:testid`、`PUT /step/:testid`
- scenario：`GET /scenario/:testid`、`PUT /scenario/:testid`
- stop：`PUT /stop/:testid`（走 `boptestLib.stop()`，若正在 Running 还会给 worker 发 `method=stop`）

### 5.1 /results 的 S3 指针回收

`PUT /results/:testid` 的处理逻辑包含：

- 若 worker 直接返回 payload：原样返回给 client
- 若 worker 返回 `{storage:"s3", key:...}` 指针：
  - Web 从 S3 拉取 msgpack blob 并 `unpack`
  - best-effort 删除该 `results/...msgpack` 临时对象（失败只 warning）

对应代码：[`service/web/server/src/routes/boptestRoutes.js`](../../service/web/server/src/routes/boptestRoutes.js)

## 6. Redis 与对象存储的作用边界

- Redis
  - `jobs` list：worker job 队列（Web 入队，worker `BLPOP`）
  - `tests:{testid}` hash：test 状态元数据（Queued/Running/host/user）
  - `<testid>:request/<testid>:response`：Web↔Worker 的 Pub/Sub 通道
  - 说明文档：[`service/docs/redis.md`](../../service/docs/redis.md)
- 对象存储（S3/MinIO）
  - 存储 testcases FMU
  - 存储 test 完成后的工作目录压缩包 `tests/<testid>.tar.gz`
  - 存储大结果快照 `results/<testid>/<uuid>.msgpack`
  - 说明文档：[`service/docs/object_storage.md`](../../service/docs/object_storage.md)

