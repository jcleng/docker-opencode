# docker-opencode

基于 Docker 的 [opencode](https://opencode.ai) 运行环境。opencode 是一款终端 AI 编程助手，本项目将其打包为可直接运行的镜像，预装 Node 24、Git、Python 以及 skills CLI。

## 目录结构

```
docker-opencode/
├── Dockerfile          # 镜像构建文件
├── docker-compose.yml  # 容器编排（host 网络，挂载工作目录）
├── scripts/
│   ├── pi-web-start    # 镜像内嵌的 pi-web 启动脚本（无 systemd 环境用）
│   └── codenomad-start # 镜像内嵌的 CodeNomad 启动脚本（自动起 opencode 服务）
└── README.md
```

## 环境组成

- 底包：`registry.cn-hangzhou.aliyuncs.com/jcleng/library-node:24`（Debian 系）
- 系统依赖：`git`、`python3`（`python` 命令由 python-is-python3 提供）、`curl`、`ca-certificates`、`tar`、`unzip`
- 全局工具：
  - `skills`（open agent skills 生态 CLI，安装后 `npx skills` / `skills` 均可用）
  - `docker` / `docker-compose`（CLI，从 `library-docker:24.0.9-cli` 复制）
  - `gh` v2.101.0（GitHub CLI）
- opencode：通过 npm `@opencode/cli` 安装到 `~/.local/bin`（当前固定 **2.5.1**，CodeNomad 要求 OpenCode V2 ≥ 2.4.2）
- pi agent：通过 npm `@earendil-works/pi-coding-agent`（pi.dev 官方包，`--ignore-scripts` 安装）提供 `pi` 命令，容器内直接 `pi` 即可启动
- **pi-web**：通过 npm `@agegr/pi-web@latest`（[GitHub](https://github.com/agegr/pi-web)）安装，提供 Pi Coding Agent 的 Web UI。该版本为**单进程架构**（`pi-web` 命令直接拉起 Next.js 服务器），无需 `pi-web install` / systemd。默认 **host `127.0.0.1`、端口 `8504`**；同时内置启动脚本 `/usr/local/bin/pi-web-start`。通过 `PI_WEB_HOSTNAME` / `PI_WEB_PORT` 环境变量可调整监听地址与端口。
- **CodeNomad**：OpenCode 的 Web 管理工作台（[GitHub](https://github.com/NeuralNomadsAI/CodeNomad)），以独立发行包装入 `/opt/codenomad`（`codenomad-rs` + `public/` + `plugins/`），支持项目多开、Git worktree、历史会话导航、MCP 管理、手机/桌面远程访问。默认 **HTTPS `9898` + 回环 HTTP `9910`**，内置启动脚本 `/usr/local/bin/codenomad-start`。
- 运行用户：`root`
- 工作目录：`/home/jcleng/work/mywork/`

## 构建镜像

镜像通过 GitHub Actions 自动构建并推送到阿里云镜像仓库，**不建议在本地手动 `docker build`**（本地环境拉取 Debian 源 / npm 包时网络不稳定，易出现超时）。

### 构建来源

构建由 [`jcleng/action-sync-images`](https://github.com/jcleng/action-sync-images) 仓库的
[`build-repo.yml`](https://github.com/jcleng/action-sync-images/actions/workflows/build-repo.yml) 工作流完成，
工作流名称为 **RUN Repo Url && PUSH AliYun**，输入参数说明：

| 参数 | 含义 | 本项目取值 |
| --- | --- | --- |
| `arg_repo_url` | 源码 git 仓库地址 | `https://github.com/jcleng/docker-opencode` |
| `arg_branch_name` | 构建分支 | `master` |
| `arg_username` | 镜像名前缀 | `gitbuild` |
| `arg_name` | 镜像名称 | `docker-opencode` |
| `arg_aliyunurl` | 阿里云仓库地址 | `registry.cn-hangzhou.aliyuncs.com` |
| `arg_aliyunuser` | 阿里云用户名 | `jcleng` |

工作流会将镜像名拼为 `arg_aliyunurl/arg_aliyunuser/arg_username-arg_name`，因此最终产物为：

```
registry.cn-hangzhou.aliyuncs.com/jcleng/gitbuild-docker-opencode
```

### 手动触发

在 `action-sync-images` 仓库的 Actions 页面选择 `build-repo.yml`，填好上述参数后 `Run workflow` 即可；
也可通过 GitHub CLI 触发：

```bash
gh workflow run build-repo.yml --repo jcleng/action-sync-images \
  -f arg_repo_url="https://github.com/jcleng/docker-opencode" \
  -f arg_branch_name="master" \
  -f arg_username="gitbuild" \
  -f arg_name="docker-opencode" \
  -f arg_aliyunurl="registry.cn-hangzhou.aliyuncs.com" \
  -f arg_aliyunuser="jcleng"
```

### 本地构建（不推荐）

本项目**不在本地构建**，一律走上面的 GitHub Actions 工作流。如仅为调试确实需要本地构建，
注意底包为 Debian 12，apt 源在 `/etc/apt/sources.list.d/debian.sources`，且 npm 的
`allow-scripts` 机制会跳过依赖的 `postinstall` 脚本（安装 `@agegr/pi-web` 时需显式允许）：

```bash
docker build -t registry.cn-hangzhou.aliyuncs.com/jcleng/gitbuild-docker-opencode .
```

## 启动容器

项目已提供 `docker-compose.yml`，使用 `host` 网络模式（每个终端复用宿主机端口），并把本地工作目录挂载进容器。

> 注意：本机环境安装的是独立版 `docker-compose`（v2.x），**不是** `docker compose` 子命令。请统一使用 `docker-compose`。

```bash
docker-compose up -d docker-opencode
# 进入容器交互式 shell
docker-compose exec docker-opencode bash
```

进入容器后即可运行：

```bash
opencode                          # 启动 opencode
pi                                # 启动 pi agent（pi.dev）
skills --help                     # 查看 skills CLI 用法
npx skills add <repo> -a opencode # 把技能安装到 opencode
pi-web-start start               # 启动 pi-web Web UI（单进程，直接拉起 pi-web 服务）
codenomad-start start             # 启动 CodeNomad（先 opencode 服务，再 Web 工作台）
```

### pi-web（Web UI）说明

pi-web 是 Pi Coding Agent 的网页界面，能让 agent session 在真实 workspace 中保持运行，并从任意浏览器（笔记本 / 手机 / 平板）监督。容器内已安装 `@agegr/pi-web@latest`（单进程架构，无需 `pi-web install`），启动脚本位于 `/usr/local/bin/pi-web-start`（来自仓库 `scripts/pi-web-start`，构建时 COPY 进镜像）。

> 重要：容器 `command` 为 `bash`，**不会自动拉起 pi-web**。每次（重新）启动容器后，需进容器手动执行 `pi-web-start start`。

`@agegr/pi-web` 是**单进程架构**（`pi-web` 命令内部 spawn Next.js 服务），无需 systemd，`pi-web-start` 负责后台拉起并等待就绪：

```bash
pi-web-start start      # 启动（后台 nohup pi-web，并轮询端口就绪）
pi-web-start status     # 查看状态
pi-web-start restart    # 重启
pi-web-start stop       # 停止
```

- 默认地址：`http://127.0.0.1:8504`（容器内）；因 `docker-compose.yml` 使用 `host` 网络模式，宿主机直接用 `http://<宿主机IP>:8504` 即可访问（无需端口映射）
- 如需容器外可达，用 `PI_WEB_HOSTNAME=0.0.0.0 pi-web-start restart`，或改 Dockerfile 的 `ENV PI_WEB_HOSTNAME` 为 `0.0.0.0`
- 也可直接用官方命令启动：`pi-web --hostname 127.0.0.1 --port 8504 --no-open`
- 更多配置见 https://github.com/agegr/pi-web

> 安全提示：pi-web 假设可信用户 / 可信仓库，请勿在没有 VPN / 防火墙 / 反向代理鉴权的情况下直接暴露到公网。

### CodeNomad（OpenCode Web 工作台）说明

CodeNomad 是 OpenCode V2 的 Web 管理工作台，支持项目多开、Git worktree、完整历史会话导航、MCP 管理、手机/桌面远程访问。镜像内以独立发行包方式安装在 `/opt/codenomad`，不依赖 systemd 和 Node.js 运行时。

> 重要：容器 `command` 为 `bash`，**不会自动拉起 CodeNomad**。每次（重新）启动容器后需进容器手动执行 `codenomad-start start`。

```bash
codenomad-start start      # 启动：先拉起 opencode 服务，再启动 CodeNomad
codenomad-start status     # 查看状态
codenomad-start restart    # 重启
codenomad-start stop       # 停止 CodeNomad（opencode 服务保留）
```

启动逻辑与端口避让：

- 先执行 `opencode service status`；若未运行，则 `opencode service set port` + `service start`。
  默认端口 49374，**若被占用会自动顺延**（49375…），避免与其他 opencode 实例冲突。
- CodeNomad 的 HTTPS `9898` / HTTP `9910` 若被占用也会自动顺延，并在日志中提示实际端口。
- 容器不带 `ss`/`netstat`，端口探测使用 bash 内置的 `/dev/tcp`，无需额外依赖。
- TLS SAN 自动收集容器所有 IPv4（host 网络下即宿主机地址），局域网 / Tailscale IP 可直接访问。

访问方式：

- 本机（宿主机）：`http://127.0.0.1:9910`
- 局域网 / 移动端：`https://<本机IP>:9898`（自签证书，首次需配对）
- 默认账号：`codenomad` / `codenomad2026`

可用环境变量覆盖（`docker-compose.yml` 的 `environment` 或 `docker exec -e`）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `CODENOMAD_HOST` | `0.0.0.0` | HTTPS 监听地址 |
| `CODENOMAD_HTTPS_PORT` | `9898` | HTTPS 端口（被占用自动顺延） |
| `CODENOMAD_HTTP_PORT` | `9910` | 回环 HTTP 端口（被占用自动顺延） |
| `CODENOMAD_SERVER_USERNAME` | `codenomad` | 登录用户名 |
| `CODENOMAD_SERVER_PASSWORD` | `codenomad2026` | 登录密码（**部署后请修改**） |
| `CODENOMAD_WORKSPACE_ROOT` | `/home/jcleng/work/mywork` | 允许打开的项目根目录 |
| `OPENCODE_SERVE_PORT` | 自动 | 强制指定 opencode 服务端口 |

远程配对（非回环地址首次访问需要）：

```bash
docker exec -it docker-opencode codenomad-rs pair --config /root/.config/codenomad
```

前提条件：CodeNomad 2.x 要求 **OpenCode ≥ 2.4.2**。镜像已固定 `2.5.1`，可用 `--build-arg OPENCODE_VERSION=x.y.z` 覆盖。

> 安全提示：CodeNomad 能在工作区内读写文件并执行命令。暴露到公网前请务必修改默认密码，并置于 VPN / 反向代理鉴权之后。

## 注意事项

- 镜像完整地址为 `registry.cn-hangzhou.aliyuncs.com/jcleng/gitbuild-docker-opencode`（含 `gitbuild-` 前缀，由 `build-repo.yml` 拼接规则决定），`docker-compose.yml` 中的 `image` 已与此对齐。
- 镜像基于 Debian 系，系统依赖使用 `apt-get` 安装；若底包改为 Alpine 系，需将包管理命令替换为 `apk add`。
- opencode 与 skills 的详细用法参见官方文档：https://opencode.ai 与 https://skills.sh；pi agent 参见 https://pi.dev

## 宿主机`opencode`命令

```shell
#!/usr/bin/env bash
docker exec -it docker-opencode bash -c "cd '$PWD' && opencode"
```
