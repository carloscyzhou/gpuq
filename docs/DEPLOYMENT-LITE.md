# 轻量部署指南（现有版本 + 后续目标）

> 本文针对 `carloscyzhou/gpuq` 当前代码。下面“现有版本”命令不要求未来开发任务已经完成。默认 Linux / Ubuntu / Debian、NVIDIA 驱动已装，Python >= 3.10。优先使用 **venv + systemd**，不要求 Docker、Redis、PostgreSQL、Node.js 或 Kubernetes。

## 1. 资源与隔离方案

- 控制端：一个 gpuq Python 进程，使用 Python 标准库 SQLite 和内置 HTTP 静态 UI。
- GPU 读取：操作系统已安装 `nvidia-smi`；如果没有 NVIDIA GPU 可用 `GPUQ_FAKE_GPU=1` 测试，但这**不是真实训练**。
- CPU/磁盘/网络增强指标：可选 `psutil`。
- 训练环境：用户在工作目录中独立准备；不把 PyTorch/CUDA 安装在 gpuq 自身 venv 中。
- 安全：管理 API 可执行任务命令，必须限制访问，不能直接公开到互联网。

## 2. 最简开发试运行

```bash
git clone https://github.com/carloscyzhou/gpuq.git
cd gpuq
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[host]'
python -m gpuq.cli serve
```

访问本机 `http://127.0.0.1:8765`。

> `host` extra 为可选 psutil；若只需要 GPU/任务队列可用 `python -m pip install -e .`。服务器必须先确认 `nvidia-smi` 可执行。

远程安全访问（无需修改默认监听）：

```bash
ssh -L 8765:127.0.0.1:8765 YOUR_USER@YOUR_SERVER
```

然后在本机访问 `http://127.0.0.1:8765`。

## 3. 推荐的单机常驻方式：systemd（手动步骤）

以下步骤为一个**建议配置示例**；在有真实任务的机器上，先检查用户名、工作目录、权限和训练所需的 Python 解释器/venv。安装示例用 root/sudo 仅用于系统设置，服务以非 root 的 `gpuq` 用户运行。

```bash
sudo useradd --system --home /var/lib/gpuq --shell /usr/sbin/nologin gpuq || true
sudo install -d -o gpuq -g gpuq -m 0750 /var/lib/gpuq
sudo install -d -o gpuq -g gpuq -m 0750 /var/lib/gpuq/logs
sudo install -d -o gpuq -g gpuq -m 0750 /srv/gpuq/work
sudo install -d -m 0755 /opt/gpuq
sudo git clone https://github.com/carloscyzhou/gpuq.git /opt/gpuq/src
sudo python3 -m venv /opt/gpuq/venv
sudo /opt/gpuq/venv/bin/python -m pip install -e '/opt/gpuq/src[host]'
```

如果 `/opt/gpuq/src` 已存在，跳过 clone，改用 git pull 并重新安装依赖。生产环境建议固定 commit/tag 并在重启前做备份。

创建仅 root 可读的 `/etc/gpuq.env`，内容（替换占位符为随机长密钥）：

```ini
GPUQ_HOST=127.0.0.1
GPUQ_PORT=8765
GPUQ_DATA=/var/lib/gpuq
GPUQ_API_KEYS=REPLACE_WITH_RANDOM_LONG_SECRET
GPUQ_METRICS_INTERVAL=5
GPUQ_POLL_INTERVAL=2
```

```bash
sudo chown root:root /etc/gpuq.env
sudo chmod 600 /etc/gpuq.env
```

创建 `/etc/systemd/system/gpuq.service`：

```ini
[Unit]
Description=gpuq GPU Training Queue
After=network.target

[Service]
Type=simple
User=gpuq
Group=gpuq
WorkingDirectory=/srv/gpuq/work
EnvironmentFile=/etc/gpuq.env
ExecStart=/opt/gpuq/venv/bin/python -m gpuq.cli serve
Restart=on-failure
RestartSec=3
UMask=0077
NoNewPrivileges=true
ProtectSystem=strict
ReadWritePaths=/var/lib/gpuq /srv/gpuq/work
ProtectHome=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gpuq
sudo systemctl status gpuq
sudo journalctl -u gpuq -f
```

**训练代码注意**：上面示例使用 `ProtectSystem=strict`，仅允许数据与工作目录写入。任务需要写出的模型、checkpoint、缓存目录必须放在允许目录内，或按实际情况增加 `ReadWritePaths`（需重启 systemd 服务）。对于不同用户、conda/venv、外部挂载目录，应据实调整，不要用 root 运行 gpuq 省事。

**现有 API Key 限制**：后端接口需要请求头 `X-Api-Key`；当前 WebUI 是否自动带此头应结合现有前端验证。如果设置 key 后页面操作返回 401，可以先通过 CLI/HTTP API 验证，不要因为 401 直接删掉认证并开放公网。后续开发应在 WebUI 中提供安全的 key/session 流程。

## 4. 健康与常用管理

```bash
nvidia-smi
sudo systemctl is-active gpuq
sudo journalctl -u gpuq --since '10 minutes ago'
sudo systemctl restart gpuq
```

CLI 示例需在控制端可访问的环境运行（或为其显式配置连接地址与 key，具体见 `gpuq --help`）：

```bash
/opt/gpuq/venv/bin/gpuq status
/opt/gpuq/venv/bin/gpuq list
/opt/gpuq/venv/bin/gpuq queue pause
/opt/gpuq/venv/bin/gpuq queue resume
```

现有的队列 pause 不会停止运行中的训练。重启当前 gpuq 服务时，其运行子进程可能被终止或标记失败；先让任务完成或准备好 checkpoint，禁止把 `systemctl restart` 当作安全暂停功能。

## 5. GPU 任务的运行环境

服务进程和训练任务**不是同一个 Python 环境要求**：

- gpuq 控制端 venv：仅 `gpuqu` 自身、可选 psutil。
- 每个训练项目可以设置 `command` 为该项目 venv 中 Python 的绝对路径；设置 `cwd` 为它的工作目录。
- 运行命令由 gpuq 使用 subprocess 直接执行；**不是自动安装依赖**。
- `CUDA_VISIBLE_DEVICES` 由调度器分配；训练代码仍需符合所用深度学习框架要求。

当前单卡 GPU 调度采用空闲显存估计与互斥；任务填写的 `vram_mb` 是预估值而不是硬配额。

## 6. Web 与网络

**推荐顺序：**
1. 本机或 SSH tunnel：最安全、额外组件最少；
2. 已有 VPN 内网：经安全评估后提供访问；
3. 互联网 HTTPS：使用现有 Nginx/Caddy/IIS 等反向代理 + 强制身份认证，并仅反代 loopback 后端，不直接裸露端口。

不要仅凭已有 `X-Api-Key` 就把任意 Python 命令运行服务暴露到公网。系统应记录所有管理动作并限制凭证权限。

## 7. 备份与升级

建议备份：
- `/var/lib/gpuq`：SQLite 数据库、任务日志，未来包括 uploads / checkpoints；
- `/etc/gpuq.env`：需单独保密；
- `/srv/gpuq/work`：用户训练文件及模型，可能很大，建议单独做增量备份。

SQLite WAL 模式下不建议在服务写入期间只复制单个 `*.db` 文件作为一致性备份。应使用 SQLite backup API，或停服务后连同 WAL/SHM 文件整体备份。

简单升级（**在没有训练运行且已备份时**）：

```bash
sudo systemctl stop gpuq
cd /opt/gpuq/src
sudo git pull --ff-only
sudo /opt/gpuq/venv/bin/python -m pip install -e '/opt/gpuq/src[host]'
sudo systemctl start gpuq
```

回滚时先切回旧版本 commit，若已做 DB schema migration，需要配套向后兼容或恢复升级前备份。不要直接降级数据库。

## 8. 后续实现目标（尚未完成）

- 一条安装脚本：`scripts/install-linux.sh`，验证依赖、创建用户、写 systemd 文件、配置访问方式。
- 一条升级脚本：按任务状态阻止不安全升级、自动生成 SQLite 一致性备份。
- UI 安全登录（session/cookie + CSRF）、角色访问和审计。
- 路径受限的项目上传、配置编辑、Checkpoint、授权的后台资源策略。
- 多节点以独立可选 agent 部署，不让单机用户承担额外服务开销。
