# gpuq 扩展开发规划（轻量单机优先）

> 状态：设计草案 | 基线：Fork `carloscyzhou/gpuq` 的 `main` 分支（2026-12-08） | 原则：保留现有 Python 标准库 + SQLite + 静态 WebUI，不提前引入 Kubernetes、Redis、Celery、PostgreSQL 或前端 Node 构建链。

## 1. 目标与范围

将 gpuq 从单机 GPU 任务队列扩展为可直接部署在 NVIDIA Linux 服务器的训练控制台。

核心目标：
1. Dashboard：GPU / CPU / RAM / 磁盘 / 网络 / 温度 / 功率、训练状态与历史曲线。
2. 任务：代码包上传、编辑元数据、创建、排队、启动、取消、重试、日志、资源使用量和历史记录。
3. 训练暂停：区分**暂停队列**、**暂挂进程**和**保存 checkpoint 后停止/恢复**；不得将暂停队列描述成暂停运行中的训练。
4. GPU 策略：指定显卡、自动分配、独占；后续支持任务申请多张 GPU、节点和资源预约。
5. 空闲策略：经所有者授权的低优先级后台**有用工作负载**（如评估/预处理），在正式训练前主动退出并释放资源；不提供伪造占用以规避服务商回收的机制。
6. 部署：单机 **Python venv + systemd** 作为默认；Docker 可选；不强制外部数据库/消息队列。

非目标（首期）：跨主机联邦、Kubernetes、强隔离的多租户不可信代码托管、任意训练框架的无损暂停。

## 2. 现有代码审查结论

| 位置 | 已有能力 | 扩展建议 |
| --- | --- | --- |
| `gpuq/config.py` | JSON 配置、`GPUQ_*` 环境变量覆盖 | 增加配置校验与分组，保持兼容 |
| `gpuq/db.py` | SQLite WAL、tasks / metrics / kv | schema 版本化迁移，新增 projects/artifacts/checkpoints/nodes |
| `gpuq/gpu.py` | `nvidia-smi` 采样、GPU 信息、功率限制 | 稳定 GPU UUID、GPU 进程归属和热插拔 |
| `gpuq/scheduler.py` | 优先级、显存阈值、单卡独占、进程启动/终止 | 原子资源预留、优雅停止、任务状态机、独立 idle 调度器 |
| `gpuq/api.py` | 任务 CRUD、日志、监控、队列暂停、可选 API key | 上传/下载、路径安全、鉴权改进、分页、审计 |
| `gpuq/webui/` | 打包的静态 Web 控制台 | 渐进增加页面，避免初期拆成前后端两套进程 |
| `packaging/` | Docker / Debian 打包 | 继续维护；默认优先 systemd 原生方式 |
| `tests/smoke.py` | fake GPU 冒烟测试 | 增加资源调度、上传及暂停/恢复集成测试 |

**特别注意当前实现：**
- `POST /api/queue/pause` 只阻止调度新的 queued 任务，不暂停已经运行的进程。
- `PATCH /api/tasks/{id}` 目前只允许编辑 queued 任务。
- `DELETE /api/tasks/{id}` 目前取消任务后删除数据库记录，不能满足训练审计/恢复需求，应增加「取消」和「永久删除」两个显式操作。
- 调度器目前每张 GPU 只允许一个 gpuq 管理的运行任务；可见外部进程显存压力，但没有全局抢占/多任务共享。
- 服务端重启后运行任务会被标记为失败；需要明确优雅关闭、进程回收及 checkpoint 策略。
- `api_keys=[]` 意味着 API 无鉴权；生产环境不应将 `0.0.0.0:8765` 直接暴露到公网。
- API 当前支持任意命令和工作目录，**拥有管理权限相当于有远程代码执行权限**。不要将其作为不可信公众平台发布。

## 3. 技术架构（最小化部署）

```text
Browser / CLI
    |
HTTPS reverse proxy (optional; local access via SSH tunnel)
    |
gpuq single Python process
    +-- static WebUI + REST API
    +-- scheduler + job subprocesses
    +-- GPU/host sampler (nvidia-smi, optional psutil)
    +-- artifact manager (future)
    +-- idle policy manager (future)
    +-- SQLite (WAL)
    |
/var/lib/gpuq/{gpuq.db,logs,uploads,projects,checkpoints}
```

- 推荐平台：Ubuntu/Debian + NVIDIA 驱动 + Python >=3.10，GPU 测试以 `nvidia-smi` 成功为准。
- 核心运行依赖：Python 标准库、系统 `nvidia-smi`；`psutil` 仅用于增强 CPU、网络和磁盘监控。
- 训练依赖独立安装于任务所需 venv/conda，避免管理服务捆绑 PyTorch/CUDA 等大型依赖。
- 单机调度状态存 SQLite，不引入 Redis；静态前端无需运行 Node 服务。
- 同一数据库只由一个主调度实例负责；未来多节点通过 coordinator + agent 扩展，禁止多进程直接竞争同一个 SQLite 调度实例。

## 4. 模块设计

### 4.1 Dashboard

- GPU：GPU UUID、index、型号、显存总量/可用、GPU 利用率、温度、功率；按卡过滤历史曲线。
- Host：CPU、RAM、磁盘容量与 IO、网络吞吐、系统 uptime。采集失败时显示 unavailable，不能把采集缺失当作 0。
- 队列：queued/running/succeeded/failed/cancelled；运行时间和最近失败原因。
- 采样：默认 5 s，前端 5 s 轮询；保留原有系统，后续按天聚合与清理历史。

### 4.2 任务与文件管理

- 项目与任务分离：project → task attempts，任务每次 rerun 产生独立 attempt 与日志。
- MVP 使用 zip 上传（后续可支持 git URL），上传到隔离的 `/var/lib/gpuq/uploads/<upload_id>` 并进行限额、校验和与安全解压。
- **禁止 Zip Slip**：拒绝绝对路径、`..`、symlink、特殊设备、非法扩展；使用安全的受控目录。
- 仅允许编辑 queued 任务的调度参数；运行中任务需要通过“克隆新版本并重新入队”更改代码/参数。
- 停止任务先 SIGTERM，允许可配置宽限期，超时才 SIGKILL；持久化日志、退出码、启动/结束时间。
- 取消后保留数据库和审计记录；永久删除要求停止状态并显式确认，同时清理关联文件。
- 限制命令的工作目录到管理员配置的 project roots；禁止通过文件 API 任意读取系统路径。

### 4.3 训练状态与 checkpoint

状态：`queued → starting → running → stopping → succeeded/failed/cancelled`，另有 `checkpointing` 和 `paused`（仅受支持的适配器）。

1. **队列暂停**：已有功能，停止提交新任务，不影响 running。
2. **进程暂停 SIGSTOP/SIGCONT**：只作为高级选项；不会释放 GPU 显存，且可能导致框架/分布式训练超时，不默认启用。
3. **推荐的“暂停并释放 GPU”**：训练框架接收停止请求 → 保存 checkpoint → 有序退出 → 标记 paused；恢复时新启动任务并加载 checkpoint。必须让训练脚本/框架显式支持；不可保证所有 Python 脚本能恢复。
4. 对 PyTorch 优先提供适配器示例，保存 model/optimizer/scheduler/RNG state、step/epoch 和训练配置；保存应为临时文件写完后原子替换。
5. 对无法 checkpoint 的任务，UI 只能提供终止/重试，不能宣称“无损暂停”。

### 4.4 GPU 调度

MVP：保留每卡独占和 vram headroom；增加 GPU UUID 和准确资源占用视图。

演进：
- Phase 2：排队优先级、手动指定 GPU、GPU 独占、显存估计、外部负载保护与温度/功耗硬保护。
- Phase 3：多 GPU 原子分配（`gpu_count`、允许 UUID 集合），通过 `CUDA_VISIBLE_DEVICES` 映射；分布式训练仍由 torchrun/DDP 等负责。
- Phase 3：可选 GPU 共享，需要明确风险：显存不足、显存碎片、实际吞吐下降；不保证显存定额强隔离。
- 保留多 GPU 锁/预留事务，防止同时分配；不存在足够空闲资源时保持 queued，不强制杀死未知外部任务。

### 4.5 空闲策略（Idle Manager）

仅在资源所有者允许时使用，目的为执行有价值的后台任务而非规避租用平台的回收机制。

- 默认关闭；允许每张 GPU 单独配置。
- `idle_after_seconds`、允许的 GPU UUID、利用率/显存可用阈值、温度上限、最大功率、后台任务工作区。
- 在无正式任务等待且 GPU 符合阈值时，启动经管理员预先批准的低优先级任务（数据整理、评估等）。
- 任何正式任务排队时，先通知后台任务保存进度与停止，确认释放显存后再正式调度；失败则报告资源冲突并阻止误启动。
- 不能保证第三方平台不会回收资源；遵循其资源和服务条款。
- 不执行无意义 busy-loop、伪造负载或隐蔽规避策略。

### 4.6 后期多节点

初期数据库可预留 `nodes`, `gpu_devices`, `task_allocations` 模型，但不部署 Agent。

- 中央控制端：REST API + scheduler + 持久化数据库。
- 每个节点一个轻量 Python Agent：heartbeats、GPU metrics、启动/停止自己的子进程。
- 节点 mTLS/短期令牌、任务租约、心跳超时与幂等执行；跨节点断连时不能重复启动同一训练。
- 多节点写入和并发大幅增加后，才评估 PostgreSQL。

## 5. REST API 迭代（提案，**尚未实现**）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/uploads` | 受限 zip 上传 |
| GET | `/api/projects` | 项目列表 |
| POST | `/api/projects` | 创建项目 |
| POST | `/api/tasks/{id}/cancel` | 停止但保留历史 |
| POST | `/api/tasks/{id}/checkpoint-stop` | 适配器支持时保存并退出 |
| POST | `/api/tasks/{id}/resume` | 从 checkpoint 新建运行尝试 |
| DELETE | `/api/tasks/{id}?permanent=true` | 二次确认的永久删除 |
| GET | `/api/gpus` | 稳定 UUID / 可分配资源 |
| GET/PUT | `/api/idle-policy` | 空闲规则（管理员） |
| GET | `/api/events` | 审计与事件 |

原有 API 尽量保留，破坏性改变在版本化路由和迁移说明中交代。上传不允许任意命令直接执行，提交任务时需要明确权限边界。

## 6. 数据与迁移

建议逐步新增：
- `schema_migrations(version, applied_at)`
- `projects(id, name, root_path, created_at)`
- `uploads(id, project_id, filename, checksum, size, stored_path, created_at)`
- `task_attempts(id, task_id, attempt, status, gpu_uuids, started_at, ended_at, exit_code, checkpoint_path)`
- `events(id, actor, action, entity, entity_id, timestamp, detail)`
- `gpu_policies(gpu_uuid, enabled, policy_json)`

开发迁移必须可重试、先备份，保留既有 tasks/metrics 表及历史数据。不得在启动时强制删除或重建数据库。

## 7. 安全及可靠性要求

- 默认监听 `127.0.0.1`；远程访问使用 SSH 隧道、VPN 或带 HTTPS/认证的反向代理。
- 现有 API Key 只保护 `/api/*`，WebUI 本身不是登录界面；公开部署应先在反代层实现登录或新增 session auth。
- 密钥用 root 可读的环境文件或受限配置存储，不写进 Git；日志不得打印密钥。
- 训练命令不是沙箱：不要执行来自不可信用户的任务；如果未来开放多人使用，必须引入 OS 用户隔离或适当的容器隔离。
- 上传文件限额、配额、输入校验、禁止目录穿越，API 设请求大小和连接超时。
- 管理服务使用专用非 root 用户；如需修改 GPU power limit，使用经过审计的最小权限 helper，不能整个服务常态 root。
- SIGTERM 处理、任务启动幂等、断电恢复、DB WAL 备份、一致性校验、日志滚动、历史 metrics 清理。
- 默认保持任务资源独占；无法证明显卡空闲时不启动后台任务。

## 8. 里程碑与验收

### V1.0 — 安全的单机基础（P0）
- [ ] 保留现有 WebUI、API 和 CLI；避免向外暴露未认证的执行接口
- [ ] 原生 systemd 安装/升级/卸载文档与运行目录固定
- [ ] 修复队列暂停与训练暂停的文案
- [ ] 任务“取消但保留”与“永久删除”分离
- [ ] 错误状态、GPU 丢失、磁盘满、重启状态恢复测试
- [ ] 添加真实无 GPU 环境的 fake-GPU CI

**验收：** 不安装 Docker/Redis/PostgreSQL，单台 Ubuntu NVIDIA 机器可开机自启、提交训练、查看日志、重启后保留任务历史。

### V1.1 — 文件与训练工作台（P1）
- [ ] 项目/任务列表与代码 zip 上传
- [ ] 参数编辑、上传校验、工作目录控制
- [ ] 静态 WebUI 中集成轻量文本编辑器（默认 textarea；Monaco 作为可选大型资源）
- [ ] 下载日志、导出任务元数据
- [ ] 上传/目录穿越/异常文件用例

**验收：** 浏览器上传项目、创建任务、观察指标、保存历史；上传不能写出项目根目录。

### V1.2 — 高级资源策略（P1）
- [ ] checkpoint 适配器 + pause/resume 状态机
- [ ] GPU UUID 与独占调度、资源和功耗保护
- [ ] 授权低优先级 Idle Manager（默认关闭）
- [ ] 时间序列保留/聚合策略

**验收：** 训练 checkpoint 停止后释放显存并可继续；后台低优先级任务能可靠让位。

### V2.0 — 多卡与多节点（P2）
- [ ] 多卡原子申请与资源锁
- [ ] Node/Agent 协议
- [ ] heartbeat、任务租约、断连处理
- [ ] 多服务器统一面板与权限模型

**验收：** 两节点运行，单任务只启动一次；节点离线后任务不会被无意重复分配。

## 9. 性能预算（设计目标，非测量结果）

- 管理控制端空闲 RSS 目标：< 150 MiB（不含训练子进程；实际依部署与 psutil 而定）。
- 默认 5 秒采样、2 秒调度；避免按秒刷新全量页面。
- 单机单实例 + SQLite；不在进程内加载大型模型权重。
- GPU 资源隔离与训练性能属于任务本身，不计入控制端预算。
- 通过 fake GPU smoke 和真实 NVIDIA 环境分别评估。

## 10. 开发规范

- Python >= 3.10，保持 stdlib-first；引入新依赖需说明体积、理由和是否 optional。
- 逐模块小 PR：每个功能附测试、README 更新、数据库迁移、回滚方法。
- 修改调度算法必须加入并发、外部负载、无 GPU、GPU 失联测试。
- 明确区分已经实现、设计中与实验性功能；绝不让 UI 显示假的成功状态。
- 上游 MIT 许可和版权声明保留；定期手动评估 upstream 更新，避免无差别覆盖本 Fork 修改。

## 11. 推荐实现顺序

先完成 V1.0 的操作安全和原生部署，再做 V1.1 上传；V1.2 checkpoint/idle 是独立模块；多节点在单机稳定后再启动。不要为了未来可能出现的多机需求现在拆微服务。

详细部署步骤参见 [`DEPLOYMENT-LITE.md`](./DEPLOYMENT-LITE.md)。
