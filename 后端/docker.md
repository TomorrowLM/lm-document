
# Docker 学习笔记

## 目录

1. [Docker 入门](#1-docker-入门)
   - 什么是 Docker
   - 为什么要用 Docker
   - Docker 是什么、适合解决什么问题
   - 镜像、容器、仓库和数据卷
   - 容器与虚拟机的区别
2. [安装与快速体验](#2-安装与快速体验)
   - Windows：Docker Desktop 与 WSL 2
   - Linux、macOS 安装入口
   - 验证安装并运行第一个容器
3. [镜像管理](#3-镜像管理)
   - 概念
   - 常用命令
      - 获取与查看镜像
      - 筛选镜像与查看空间
      - 删除镜像
      - 使用 commit 观察分层
   - 使用 Dockerfile 构建镜像
      - Dockerfile 与构建上下文
      - 实战：构建 Nginx 静态页面镜像
      - 常用指令怎么用
      - 注意事项
   - 其他镜像制作与迁移方式
   - 镜像实现原理
4. [容器管理](#4-容器管理)
   - 概念与生命周期
   - 创建、启动与配置容器
   - 查看状态与排查
   - 在运行中的容器执行命令
   - 停止、重启与删除
5. [数据持久化](#5-数据持久化)
   - 概念
   - 5.1 数据卷
   - 5.2 挂载主机目录
   - 5.3 tmpfs 挂载
   - 本章小结
6. [Docker Compose](#6-docker-compose)
   - Compose 是什么
   - 安装与检查
   - 完整配置总览
      - 架构与项目目录
      - 准备环境变量和 Compose 文件
      - Compose 字段说明
         - 三处 volumes 的区别
      - 服务职责与请求链路
         - Web 前端
         - Nginx 网关
         - Python 后端
         - PostgreSQL 数据库
      - 启动、验证与清理
   - 多服务通信与常见问题
7. [网络与外部访问](#7-网络与外部访问)
   - 端口映射与访问地址
   - 主机防火墙和云服务器安全组
   - 数据库远程访问与安全注意事项
8. [常见应用实践](#8-常见应用实践)
   - 项目目标与整体架构
   - 项目目录与配置文件
   - Dockerfile 和 Docker Compose 的关系
   - Dockerfile：构建后端项目镜像
   - Nginx：项目访问入口
   - 接入 Redis
   - 接入 MySQL
   - 使用 Compose 运行完整项目
   - 项目联调与验证
   - 日常管理与问题排查
9. [备份与迁移](#9-备份与迁移)
   - 镜像的保存与加载
   - 容器导出、导入及其限制
   - 数据卷与绑定目录的备份恢复
   - 为已有容器迁移数据
   - MySQL 备份的一致性注意事项
10. [镜像仓库](#10-镜像仓库)
    - Docker Hub 基本使用
    - 腾讯云 TCR：登录、标记、推送和拉取
11. [进阶入口与常见问题](#11-进阶入口与常见问题)
    - 镜像拉取失败、端口占用、容器退出等排查
    - 官方文档与学习资料

## 1 Docker 入门

### 什么是 Docker
Docker 是一个用于构建、分发和运行容器的开源平台。它把应用及其用户态依赖打包成标准镜像，再从镜像启动容器。镜像不包含宿主机内核；目标环境的 CPU 架构、内核能力、配置和外部依赖仍会影响运行结果。

虚拟机虚拟硬件并运行完整的客户机操作系统；Linux 容器在宿主机内核上运行隔离进程。容器通常启动更快、基础开销更少，但与虚拟机的隔离边界不同。

| 对比项 | 容器 | 传统虚拟机 |
| :--- | :--- | :--- |
| 虚拟化层 | 在宿主机操作系统上隔离进程，共享 Linux 内核 | 虚拟硬件上运行独立的客户机操作系统 |
| 启动与基础开销 | 通常较快、较少 | 需启动客户机操作系统，通常较多 |
| 运行性能 | 许多工作负载接近原生，实际表现因应用与主机而异 | 受虚拟化层和工作负载影响 |
| 隔离边界 | 共享宿主机内核 | 有独立客户机操作系统，适用于需要不同内核或更强隔离的场景 |
| 单机部署密度 | 通常可容纳更多实例，仍受资源需求限制 | 每个实例都运行客户机操作系统，资源占用较高 |

![传统虚拟机架构](https://1881212762-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M5xTVjmK7ax94c8ZQcm%2Fuploads%2Fgit-blob-6e94771ad01da3cb20e2190b01dfa54e3a69d0b2%2Fvirtualization.png?alt=media)
![Docker 容器架构](https://1881212762-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M5xTVjmK7ax94c8ZQcm%2Fuploads%2Fgit-blob-5c1a41d44b8602c8f746e8929f484a701869ca25%2Fdocker.png?alt=media)

上图引自《Docker 从入门到实践》第 1.2 节；该书采用 CC BY-NC-SA 4.0 许可。

- **Linux 技术基础**：Namespaces 隔离进程、网络和挂载等资源；cgroups 计量或限制 CPU、内存、I/O；UnionFS/OverlayFS 支持镜像分层。
- **运行架构**：Docker 客户端向守护进程发出请求；常见 Linux Docker Engine 使用 containerd 管理容器生命周期，runc 按 OCI 运行时规范创建容器。具体实现会随平台和版本演进。
- **发展与生态**：Docker 起源于 dotCloud 的内部项目，2013 年 3 月开源，同年年底公司更名为 Docker, Inc.；Docker 0.9 引入 libcontainer，随后发展出 runC，并于 2015 年推动 OCI 容器标准化。Docker 主要以 Go 语言开发，相关生态还包括 Kubernetes、Podman 等。
- **版本提示**：教程以 Docker Engine v29.x 为基准，并提到 v29 全新安装默认使用 containerd image store；实际行为以所用版本的 Docker 官方文档为准。

更多内容见教程[“什么是 Docker”](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/01_introduction/1.2_what)。

### 为什么要用 Docker

Docker 主要用于减少环境差异、提高软件交付的可重复性。常见问题包括：

- **开发环境能运行，部署后却失败**：开发、测试、生产环境的 Python、Node.js、Java 等运行时、依赖版本、操作系统设置或环境变量不一致；本机额外安装的工具也可能成为未记录的依赖。
- **配置新环境费时**：新成员需要安装运行时和依赖并逐一排查问题；配置步骤遗漏或未记录时，环境难以复现。
- **服务器迁移容易遗漏**：原服务器的配置文档缺失或无人维护，新机器可能缺少依赖和启动参数。

核心流程是**构建镜像、在测试环境验证，再将同一镜像部署到兼容的目标环境**。镜像可减少重复配置，但不能消除 CPU 架构、内核、网络、挂载数据、环境变量和外部服务的差异。

```mermaid
flowchart LR
   A[开发环境] -->|构建| B[Docker 镜像]
   B -->|同一镜像| C[测试环境验证]
   C -->|验证通过| D[兼容的生产环境]
   A -. 环境和依赖差异 .-> E[行为可能不一致]
```

主要优势和适用场景：

1. **环境一致性**：镜像可包含应用代码、运行时、库、工具和默认配置；CPU 架构、宿主机内核、环境变量、网络、卷和外部服务仍须匹配。
2. **更快启动**：容器通常无需为每个应用启动完整客户机操作系统。教程列出的空系统、MySQL 和 Web 应用启动时间是特定环境下的演示数据，不是性能保证。
3. **资源利用**：容器共享宿主机内核，减少重复运行操作系统的开销。教程以 64 GB 服务器举例比较可用于应用的内存（约 18 GB 与约 60 GB）；此为基于特定假设的说明，不是通用估算。
4. **持续交付**：Dockerfile 描述可重复、可追踪的构建过程，可串联代码提交、构建、容器内测试和部署，配合 GitHub Actions 等工具形成 CI/CD 流程。
5. **便于迁移**：镜像可用于本地 macOS、Windows、Linux，公有云、私有数据中心和边缘设备；运行前要核对操作系统、CPU 架构、内核、网络及外部依赖。
6. **适合微服务**：服务可隔离、独立构建、部署和扩缩容，也可使用不同语言与框架。

Docker 不适合所有场景：运行不受信任代码或需要更强隔离时应评估虚拟机；依赖特殊内核、内核模块或硬件的应用可能需要其他方案；传统 Windows 原生应用和桌面图形程序也可能不适合直接容器化。

更多内容见教程[“为什么要用 Docker”](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/01_introduction/1.3_why)。

### 镜像、容器、仓库和数据卷

- **镜像（Image）**：包含程序、依赖和默认配置的只读模板；一个镜像可以创建多个容器。
- **容器（Container）**：镜像的运行实例，通常有隔离的进程空间和独立的可写层。停止、重启的是同一个容器；重新运行镜像通常会创建新容器。
- **镜像仓库（Registry）**：存放和分发镜像的服务，例如 Docker Hub 和腾讯云 TCR。
- **数据卷（Volume）**：由 Docker 管理的持久化存储，生命周期独立于容器。

### 容器与虚拟机的区别

- Linux 容器共享运行它们的 Linux 内核，通常比需要运行独立操作系统的虚拟机更轻量。
- Windows 上的 Linux 容器通常运行在 WSL 2 或 Linux 虚拟机内。
- 容器隔离不等于绝对安全：仍需更新镜像、限制权限和网络访问，不要随意挂载敏感目录或 Docker socket。

## 2 安装与快速体验

### Windows：Docker Desktop 与 WSL 2

#### 1. 概念

- **WSL 2**：让 Windows 运行 Linux 发行版，例如 Ubuntu。
- **Docker Desktop**：提供图形界面和 Windows 集成，可通过 WSL 2 后端运行 Linux 容器。
- **Docker Engine**：负责运行容器；也可以直接安装在 WSL 的 Ubuntu 中，不依赖 Docker Desktop。

#### 2. 使用场景

- **想快速上手、使用图形界面**：选择 Docker Desktop + WSL 2。
- **想学习 Linux 和服务器操作**：选择 WSL 2 + Ubuntu + Docker Engine。
- **需要 Windows 容器**：选择 Docker Desktop 全用户安装模式，并检查 Windows 系统版本要求；WSL 中的 Docker Engine 用于 Linux 容器。
- 本机原笔记记录的学习环境是 `Ubuntu-D` + Docker Engine，发行版位于 `D:\software\backend\WSL\Ubuntu`；实际名称和位置以本机配置为准，绑定挂载的数据可能存放在其他位置。

两条路线通常连接不同的 Docker 守护进程，镜像、容器和数据卷不会自动共享。建议日常只选一条路线；切换前先备份数据，并参考 [Docker 的 WSL 说明](https://docs.docker.com/desktop/features/wsl/)处理已有 Engine 或 CLI，避免冲突。

#### 3. API 说明

##### `wsl.exe`

- `wsl.exe --list --verbose`：查看发行版名称及其 WSL 版本。
- `wsl.exe -d Ubuntu`：进入名为 `Ubuntu` 的发行版，名称应按实际情况替换。
- `wsl.exe --shutdown`：停止所有 WSL 实例；执行前先保存工作。
- 更多参数见[微软 WSL 命令参考](https://learn.microsoft.com/windows/wsl/reference)。

##### `docker`

- `docker version`：查看客户端和守护进程版本；同时显示 Client 和 Server 的版本信息表示已连接。
- `docker compose version`：查看 Compose 版本。
- `docker run --rm hello-world`：运行测试镜像，本地没有时先拉取；退出后自动移除测试容器。

##### `systemctl`

- `sudo systemctl enable --now docker`：在启用 systemd 的 Ubuntu 中立即启动 Docker，并设置为随发行版启动。
- `systemctl is-active docker`：检查服务状态，`active` 表示正在运行。

#### 4. 示例

**路线 A：Docker Desktop + WSL 2**

1. 按 [Docker Desktop Windows 安装说明](https://docs.docker.com/desktop/setup/install/windows-install/)检查系统和虚拟化要求，安装并启动 Docker Desktop。
2. 选择 WSL 2 后端和 Linux 容器模式；使用此后端不需要额外启用 Hyper-V。若要在 Ubuntu 终端中使用 Docker，可在 Docker Desktop 的设置中开启对应发行版的 WSL Integration。
3. 在 Windows PowerShell 中执行 `docker version` 和 `docker run --rm hello-world` 验证。

**路线 B：WSL 2 + Ubuntu + Docker Engine**

1. **检查或安装 Ubuntu**：先在 Windows PowerShell 中执行 `wsl.exe --list --verbose`，查看已安装的发行版、运行状态和 WSL 版本，避免重复安装。

   - **已有 Ubuntu 且 `VERSION` 为 `2`**：直接进入下一步。
   - **已有 Ubuntu 但 `VERSION` 为 `1`**：先备份数据，再执行 `wsl.exe --set-version Ubuntu 2`，将该发行版转换为 WSL 2。命令中的 `Ubuntu` 应替换为实际名称。
   - **尚未安装 Ubuntu**：在管理员 PowerShell 中执行 `wsl.exe --install -d Ubuntu`；`-d` 指定要安装的发行版。按提示重启并在首次启动时创建 Linux 用户，然后返回 PowerShell 再次确认 `VERSION` 为 `2`。

   新安装时如需指定位置，且 `wsl.exe --help` 显示支持 `--location`，可用以下命令**代替**上面的安装命令：

   ```powershell
   wsl.exe --install -d Ubuntu --location "D:\WSL\Ubuntu" --no-launch
   ```

   - `--location` 指定新发行版的存储目录；请使用未被现有发行版占用的目录。
   - `--no-launch` 表示安装后不立即启动；下一步进入 Ubuntu 时再完成首次设置。

2. **进入 Ubuntu 并检查 systemd**：`systemd` 是 Linux 的服务管理器，后续使用它启动和管理 Docker。

   - 在 Windows PowerShell 中执行 `wsl.exe -d Ubuntu`，进入指定发行版；名称为 `Ubuntu-D` 时相应替换。首次进入时按提示创建 Linux 用户。
   - 在 Ubuntu 终端中执行 `ps -p 1 -o comm=`，查看 1 号进程的名称：`-p 1` 选择该进程，`-o comm=` 仅输出名称。如果结果是 `systemd`，直接进入第 3 步。

   如果结果不是 `systemd`，参考 [微软的 WSL systemd 说明](https://learn.microsoft.com/zh-cn/windows/wsl/systemd)，在 Ubuntu 中执行 `sudo nano /etc/wsl.conf`，以管理员权限编辑 WSL 配置。在已有 `[boot]` 节中加入 `systemd=true`；没有该节时添加以下内容，不要覆盖其他配置：

   ```ini
   [boot]
   systemd=true
   ```

   `systemd=true` 表示让该发行版启动时使用 systemd。在 nano 中按 `Ctrl+O`、回车保存，再按 `Ctrl+X` 退出。然后输入 `exit` 退出 Ubuntu，在 Windows PowerShell 中执行：

   ```powershell
   wsl.exe --shutdown
   wsl.exe -d Ubuntu
   ```

   - `wsl.exe --shutdown`：停止所有 WSL 发行版及其服务，使配置在重启后生效；执行前先保存其他 WSL 工作。
   - `wsl.exe -d Ubuntu`：重新进入 Ubuntu；发行版名称按实际情况替换。
   - 重新进入后再次执行 `ps -p 1 -o comm=`；确认输出为 `systemd` 再继续，否则按微软文档检查 WSL 版本及依赖。

3. **安装 Docker Engine**：在 Ubuntu 中先按 [Docker Engine Ubuntu 安装说明](https://docs.docker.com/engine/install/ubuntu/)检查系统版本并配置 Docker 官方 apt 仓库，使包管理器能找到 Docker 软件包。然后执行：

   ```bash
   sudo apt update
   sudo apt install docker-ce docker-ce-cli containerd.io \
     docker-buildx-plugin docker-compose-plugin
   ```

   - `sudo`：以管理员权限执行命令，可能需要输入 Ubuntu 用户密码。
   - `apt update`：更新软件包列表，不会升级已安装的软件。
   - `apt install`：安装指定软件包及所需依赖。
   - `docker-ce` / `docker-ce-cli`：分别提供 Docker 服务和命令行；`containerd.io` 管理容器运行。
   - `docker-buildx-plugin` / `docker-compose-plugin`：分别用于构建镜像和使用 Compose 管理多容器。

4. **启动并验证 Docker**：继续在 Ubuntu 中执行：

   ```bash
   sudo systemctl enable --now docker
   systemctl is-active docker
   sudo docker version
   sudo docker compose version
   sudo docker run --rm hello-world
   ```

   - `systemctl enable --now docker`：设置 Docker 随 Ubuntu 启动，并立即启动服务。
   - `systemctl is-active docker`：查看服务是否运行；输出 `active` 表示正在运行。
   - `docker version`：查看客户端和服务端版本；同时出现 Client 和 Server 的版本信息表示已连接。
   - `docker compose version`：检查 Compose 插件是否可用。
   - `docker run --rm hello-world`：运行测试容器；出现 `Hello from Docker!` 表示测试成功。`--rm` 会在容器退出后删除容器，不删除镜像。

   本地没有 `hello-world` 时需要从 Docker Hub 下载；若已显示 Server 的版本信息但下载超时，优先检查网络和代理。

5. **可选：免 `sudo` 使用 Docker**：仅对可信用户在 Ubuntu 中执行 `sudo usermod -aG docker "$USER"`。其中 `-aG` 将用户追加到 `docker` 组而不移除原有组，`$USER` 表示当前用户名。

   退出并重新登录 WSL 后，用 `docker ps` 验证；若权限未生效，保存工作后从 Windows 执行 `wsl.exe --shutdown` 并重新进入。`docker` 组具有接近 root 的权限，不要在共享环境中随意授权，参见 [Docker 官方说明](https://docs.docker.com/engine/install/linux-postinstall/)。未加入该组时，后续 Ubuntu 中的 `docker` 命令需加 `sudo`。

- 路线 B 的后续练习应在 Ubuntu 中使用 Linux/bash 命令；Windows 侧不会因此自动获得 `docker` 命令。在 PowerShell 或 Git Bash 中，可用 `wsl.exe -d Ubuntu-D -- sudo docker ps` 调用 WSL 内的 Docker；发行版名称按实际情况替换。
- 笔记中的 `Ubuntu-D` 可从 Windows 文件资源管理器通过 `\\wsl$\Ubuntu-D` 访问；不要用 Windows 工具直接修改 `ext4.vhdx`。迁移或注销发行版前应先备份并验证；`wsl.exe --unregister` 会删除该发行版的数据。

### Linux、macOS 安装入口

- **Linux**：按发行版对应的 [Docker Engine 安装文档](https://docs.docker.com/engine/install/)安装并启动服务。Docker 守护进程权限很高，不要随意将用户加入有 Docker 管理权限的用户组。
- **macOS**：根据芯片类型，按 [Docker Desktop 安装文档](https://docs.docker.com/desktop/setup/install/mac-install/)安装并启动。

### 验证安装并运行第一个容器

在 Linux/bash 或 Windows PowerShell 中检查并运行：

```bash
docker version
docker run --rm hello-world
```

`docker run` 必须指定镜像；本例需要联网下载 `hello-world`，成功后输出欢迎信息。`--rm` 会在进程结束后自动移除这次的临时容器，不会删除镜像。

**练习约定**：选择仓库以外的独立工作目录，以下命令均从该目录执行；标有特定系统的命令只在对应终端运行。先用 `docker ps -a`、`docker volume ls` 检查名称，确认端口未被占用；若有冲突，改用新名称或端口，并同步修改后续引用。示例中的版本标签可能更新，生产环境应固定经验证的具体版本或镜像摘要。

## 3 镜像管理

### 概念

- **镜像**是创建容器的只读模板，包含应用、依赖和默认配置；一个镜像可以创建多个容器。
- **镜像仓库**用于存放和分发镜像；镜像不在本地时，Docker 通常会先从仓库拉取。
- **容器**是镜像的运行实例，拥有独立的可写层；删除容器会删除该可写层中的数据，不会因此删除镜像。

本节参考 [Docker 从入门到实践：使用镜像](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/04_image)，以下命令适用于 Linux/bash 和 Windows PowerShell；WSL 独立安装 Docker Engine 时，应在 WSL 终端执行。

### 常用命令

以下按用途分组；先了解命令格式和参数，再运行示例。命令中的名称、路径等为占位内容，执行前替换为实际值。

#### 获取与查看镜像

常用格式：

```text
docker pull [选项] 镜像名[:标签|@摘要]
docker image ls [选项] [仓库名]
docker image inspect 镜像名[:标签]
```

- `docker pull` 下载镜像；省略仓库地址时默认使用 Docker Hub，省略标签时默认使用 `latest`。
- `docker image ls` 查看本地镜像；`docker image inspect` 查看指定镜像的详细信息。
- `--platform` 可指定目标平台；`-a` 会拉取仓库的所有标签，可能占用大量空间。
- 标签可能指向更新后的镜像；摘要用于标识内容。多平台镜像还需核对目标系统和 CPU 架构，摘要本身不能证明发布者可信。

示例：

```bash
docker pull alpine:3.22
docker image ls --digests alpine
docker image inspect alpine:3.22
```

拉取时可看到各层下载进度；已有相同层时 Docker 可以复用。拉取失败时检查镜像名、标签、网络、代理和私有仓库权限，只使用可信镜像源。

有关摘要和标签的区别，参见 [Docker 镜像拉取说明](https://docs.docker.com/reference/cli/docker/image/pull/)和[构建最佳实践](https://docs.docker.com/build/building/best-practices/)。

#### 筛选镜像与查看空间

常用格式：

```text
docker image ls [选项] [仓库名]
docker system df
```

- `docker image ls`（简写为 `docker images`）列出本地镜像；可指定仓库名缩小范围。
- `--filter` 可按 `dangling`、`reference`、`label`、`before`、`since` 筛选；`-a` 显示更多镜像，`-q` 仅输出 ID，`--no-trunc` 显示完整内容，`--format` 自定义输出。
- `docker system df` 查看镜像、容器、卷和构建缓存的空间概况。

示例：

```bash
docker image ls
docker image ls alpine
docker image ls --filter dangling=true
docker system df
```

- `dangling=true` 查找没有标签且不作为其他镜像中间层的虚悬镜像；不要仅凭 `<none>` 判断内容可以删除。
- 输出通常包含仓库名、标签、镜像 ID、创建时间和大小；相同镜像层可能被复用，因此列表大小不能简单相加为磁盘占用。传输大小与本地占用也可能不同。

#### 删除镜像

常用格式：

```text
docker image rm 镜像名[:标签|ID|摘要]
docker image prune [选项]
```

- `docker image rm`（简写为 `docker rmi`）删除指定镜像或标签；ID 缩写必须足以唯一识别。
- 删除某个标签时，其他标签可能仍指向同一镜像；删除失败时先检查容器和镜像依赖，不要盲目强制删除。
- `docker image prune` 清理未使用的虚悬镜像；加 `-a` 会扩大到所有未被容器引用的镜像，可能包含带标签的镜像。`-f` 跳过确认，不建议直接使用。
- `until` 按镜像创建时间筛选，不是最近使用时间。删除镜像不等于备份数据。

示例：先检查是否有容器使用目标镜像，再删除：

```bash
docker ps -a --filter ancestor=alpine:3.22
docker image rm alpine:3.22
```

批量清理前核对影响范围，参见 [Docker 清理说明](https://docs.docker.com/reference/cli/docker/image/prune/)。

#### 使用 commit 观察分层

常用格式：

```text
docker diff 容器名
docker commit [选项] 容器名 镜像名:标签
docker history 镜像名:标签
```

`docker diff` 查看容器文件系统变化；`docker commit` 将变化和部分配置保存为新镜像；`docker history` 查看镜像历史。此流程适合观察镜像层，不建议作为日常构建方式，因为手工操作不易复现，也可能把临时文件或敏感数据写入镜像。

实战前确认容器名 `docker-image-commit-demo` 和镜像名 `local/image-commit-demo:1.0` 未被使用。挂载卷和绑定目录的数据不会被提交，需要单独备份。

```bash
docker run -d --name docker-image-commit-demo nginx:stable-alpine
docker exec docker-image-commit-demo touch /tmp/image-demo.txt
docker diff docker-image-commit-demo
docker commit docker-image-commit-demo local/image-commit-demo:1.0
docker history local/image-commit-demo:1.0
docker run --rm local/image-commit-demo:1.0 ls /tmp/image-demo.txt
```

1. 第一个命令启动不发布端口的练习容器；`exec` 在容器可写层创建文件。
2. `docker diff` 的 `A`、`C`、`D` 分别表示新增、修改、删除；最后一条命令检查新镜像中是否有该文件。
3. 提交时默认会短暂暂停运行中的容器。练习结束后，确认容器不再需要再停止并删除。

### 使用 Dockerfile 构建镜像

#### Dockerfile 与构建上下文

`Dockerfile` 是构建镜像的配方，记录基础镜像、要放入镜像的文件和容器启动方式。执行 `docker build` 时还要指定**构建上下文**：一个目录，Docker 会把其中可用的文件发送给构建过程。`COPY` 的源文件路径相对于这个目录。

```text
项目目录
└── docker-build-demo/       ← 构建上下文
    ├── Dockerfile
    └── index.html
```

基本流程：准备文件 → `docker build` 读取 Dockerfile 和构建上下文 → 生成镜像 → `docker run` 根据镜像创建并启动容器。

#### 实战：构建 Nginx 静态页面镜像

这个练习把一个网页文件复制进 Nginx 镜像，构建新镜像，再用容器发布页面。

1. 在当前工作目录创建 `docker-build-demo` 目录，并在其中创建 `index.html`：

   ```html
   <!doctype html>
   <html lang="zh-CN"><meta charset="utf-8"><title>Docker</title><body>Hello Docker</body></html>
   ```

2. 在 `docker-build-demo` 目录中创建名为 `Dockerfile` 的文件（文件名没有扩展名）：

   ```dockerfile
   # 选择 Nginx 作为基础镜像
   FROM nginx:stable-alpine
   # 将网页复制到 Nginx 默认站点目录
   COPY index.html /usr/share/nginx/html/index.html
   ```

   - `FROM`：选择已有的 Nginx 镜像作为起点。
   - `COPY`：从构建上下文复制 `index.html` 到镜像里 Nginx 默认提供网页的路径。

3. 回到包含 `docker-build-demo` 的当前工作目录，构建镜像并检查结果：

   ```bash
   docker build -t local/dockerfile-demo:1.0 ./docker-build-demo
   docker image ls local/dockerfile-demo
   docker image inspect local/dockerfile-demo:1.0
   ```

   - `docker build -t local/dockerfile-demo:1.0 ./docker-build-demo`：读取 `./docker-build-demo/Dockerfile`，把该目录作为构建上下文；`-t` 给新镜像设置名称和标签。最后的 `1.0` 是标签，便于区分版本。
   - `docker image ls local/dockerfile-demo`：查看匹配名称的本地镜像。
   - `docker image inspect local/dockerfile-demo:1.0`：查看该镜像的详细配置。构建成功时，后两条命令能找到刚生成的镜像。

4. 用刚构建的镜像启动容器：

   ```bash
   docker run -d --name dockerfile-demo-web -p 127.0.0.1:18070:80 local/dockerfile-demo:1.0
   ```

   - `-d`：让 Nginx 在后台运行。
   - `--name dockerfile-demo-web`：设置容器名，方便后续查看和清理。
   - `-p 127.0.0.1:18070:80`：把本机 `18070` 端口映射到容器的 `80` 端口，并只允许本机访问。
   - `local/dockerfile-demo:1.0`：指定要运行的镜像。

5. 浏览器访问 `http://127.0.0.1:18070/`，应看到 `Hello Docker`。结束练习后停止并删除容器；镜像仍保留：

   ```bash
   docker stop dockerfile-demo-web
   docker rm dockerfile-demo-web
   ```

   `docker stop` 停止容器，`docker rm` 删除已停止的容器。重新运行时可再次使用已有镜像，不必重新构建。

#### 常用指令怎么用

下面的 Python Dockerfile 展示构建应用镜像时常见的指令。它假设构建上下文中有 `requirements.txt` 和 `app.py`；实际文件名和启动命令应按项目调整。

```dockerfile
# 选择带 Python 运行时的基础镜像
FROM python:3.12-slim
# 设置后续构建和启动命令的工作目录
WORKDIR /app
COPY requirements.txt ./
# 构建镜像时安装依赖
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py ./
ENV PYTHONUNBUFFERED=1
EXPOSE 8000
# 容器启动时在前台运行应用
CMD ["python", "app.py"]
```

- `FROM`：选择 Python 运行时基础镜像。
- `WORKDIR /app`：设置后续 `COPY`、`RUN` 和默认启动命令使用的工作目录；目录不存在时会创建。
- `COPY`：把构建上下文里的文件放入镜像。先复制依赖清单并安装，再复制应用文件，修改应用代码时可减少重复安装依赖。
- `RUN`：在构建镜像时执行安装依赖的命令；它不是容器启动后执行的命令。
- `ENV`：设置容器运行时可读取的环境变量；不要用它保存密码或密钥，因为值会进入镜像配置。
- `EXPOSE 8000`：说明应用在容器内使用 `8000` 端口，不会自动开放主机端口；要从主机访问仍需在 `docker run` 用 `-p`。
- `CMD`：设置容器默认启动命令。容器需要有持续运行的前台进程，否则进程退出后容器也会停止。
- `ENTRYPOINT`：适合固定容器的主程序；常与 `CMD` 搭配，`ENTRYPOINT` 放程序，`CMD` 提供默认参数。例如 `ENTRYPOINT ["python"]` 配合 `CMD ["app.py"]`，默认启动 `python app.py`；运行时传入新参数会替换默认的 `CMD` 参数。

#### 注意事项

- `COPY` 只能读取构建上下文中的文件；用 `.dockerignore` 排除 `.git`、依赖缓存、日志和 `.env` 等无关或敏感文件。
- 构建上下文越大，发送和处理文件通常越多；不要把无关目录作为上下文。
- 如果怀疑构建缓存影响结果，可在包含 `docker-build-demo` 的目录执行 `docker build --no-cache -t local/dockerfile-demo:1.0 ./docker-build-demo`；`--no-cache` 会重新执行构建步骤，正常构建不必总加。
- `stable-alpine` 是可变标签；正式环境应按需要固定并验证镜像版本或摘要。

### 其他镜像制作与迁移方式

1. **导入根文件系统**：`docker import` 可将准备好的根文件系统归档导入为新镜像。归档必须来自可信来源并核验完整性；导入结果不等同于原镜像，启动命令等配置可能需要另行设置。
2. **保存和加载镜像**：`docker save` 将镜像及其可用层和标签保存为归档，`docker load` 从归档恢复；适合离线迁移和备份，也可以使用镜像仓库分发。
3. **区分容器导出**：`docker export` / `docker import` 处理容器文件系统快照，不能替代完整镜像保存，也不包含挂载数据。

归档文件可能覆盖同名目标，保存前先检查路径；镜像归档不包含卷数据，迁移时还需单独备份数据和运行配置。具体命令见第 9 节。

### 镜像实现原理

- **镜像层**：镜像由只读层组成；新层记录相对前一层的文件变化。相同的层可以被多个镜像复用，减少重复下载和存储。
- **容器层**：启动容器时在镜像层之上添加可写层；读取时呈现合并后的文件视图。修改底层文件通常涉及写时复制（CoW），删除底层文件则通过白障（whiteout）标记在合并视图中隐藏。
- **数据边界**：删除容器会移除其可写层，卷和绑定挂载通常独立保留；在上层删除文件不会改变底层镜像，也不等于清除底层中的敏感信息。
- **内容寻址**：Docker 使用内容摘要标识和校验镜像相关对象；镜像 ID、仓库摘要和各层摘要的用途不同，不应视为同一个值。
- **存储后端**：Docker Engine 29 及以后版本的全新安装默认使用 containerd image store 和 snapshotter；从旧版本升级的环境可能继续使用原存储驱动。实际行为以 `docker info` 和当前配置为准，详见 [Docker 存储说明](https://docs.docker.com/engine/storage/containerd/)。

## 4 容器管理

### 概念与生命周期

容器是镜像的运行实例。`docker run` 通常会创建并启动一个新容器；容器主进程结束后，容器会停止，但停止的容器仍然存在，可以再次启动。

```mermaid
flowchart LR
    I[镜像] -->|docker run| R[运行中]
    R -->|主进程退出或 stop| S[已停止]
    S -->|start| R
    S -->|rm| D[已删除]
```

### 创建、启动与配置容器

`docker run` 根据镜像创建并启动容器。端口、数据卷和环境变量等设置，都在创建容器时作为选项传入。

常用格式：

```text
docker run [选项] 镜像 [命令] [参数...]
```

方括号表示可选内容。选项写在镜像名之前；镜像名后可以指定容器启动时运行的命令，省略时使用镜像默认命令。示例中的容器名或主机端口如已被占用，请替换并同步修改后续命令。

每条命令保持一行；一个代码块中有多条命令时，每条命令各占一行。

#### 选择运行方式

- **运行一次性命令**：命令完成后容器退出；`--rm` 会自动删除容器。

  ```bash
  docker run --rm alpine:3.22 echo hi
  ```

- **交互式使用 shell**：`-i` 保持输入，`-t` 分配终端，通常组合为 `-it`。输入 `exit` 后容器停止；这里没有 `--rm`，所以容器仍保留。

  ```bash
  # 首次创建并进入容器；输入 exit 退出后，再执行下一条命令
  docker run -it --name docker-shell-demo alpine:3.22 sh
  # 重新启动并连接这个已停止的容器
  docker start -ai docker-shell-demo
  ```

- **后台运行服务**：`-d` 让容器在后台运行，`--name` 设置容器名。此例将 Nginx 的容器端口映射到本机 `18080` 端口。

  ```bash
  docker run -d --name docker-manage-demo -p 127.0.0.1:18080:80 nginx:stable-alpine
  ```

  服务启动后访问 `http://127.0.0.1:18080/`。容器 ID 返回成功不代表服务一定就绪，可用后面的状态和日志命令检查。

#### 配置端口和环境变量

- `-p 主机地址:主机端口:容器端口`：把主机端口转发到容器端口。绑定 `127.0.0.1` 时只允许本机访问；应用还必须监听容器内可访问的地址。
- `-e 名称=值`：为容器设置环境变量。不要把真实密码直接写进会提交或共享的命令、脚本或文档。

例如，为一次性练习容器传入一个普通环境变量：

```bash
docker run --rm -e DEMO_NAME=learner alpine:3.22 printenv DEMO_NAME
```

#### 为数据库配置持久化存储

数据库容器需要把数据目录挂载到 Docker 数据卷。数据卷独立于容器的可写层，删除容器不会自动删除这个命名卷。

依次创建数据卷并启动 PostgreSQL 18。两条命令分别占一行，第二条通过 `-v` 使用刚创建的数据卷：

```bash
docker volume create pgdata
docker run -d --name pg-demo -e POSTGRES_PASSWORD=local-dev-password -p 127.0.0.1:15432:5432 -v pgdata:/var/lib/postgresql postgres:18
```

- `-v pgdata:/var/lib/postgresql`：冒号左边是数据卷名，右边是 PostgreSQL 18 容器内的数据目录。
- `POSTGRES_PASSWORD`：设置初始数据库密码；示例密码仅用于本地练习。
- `-p 127.0.0.1:15432:5432`：把本机 `15432` 转发到容器内 PostgreSQL 的 `5432`，仅本机可连接。
- 如果停止后要再次启动同一容器，使用 `docker start pg-demo`；不要重新运行同名容器。

删除 `pg-demo` 容器不会删除 `pgdata`。删除数据卷会一并删除其中的数据；清理前确认不再需要这些数据。

### 查看状态与排查

按顺序检查容器是否运行、启动日志是否有错误，再查看完整配置：

```bash
docker ps
docker ps -a
docker logs --tail 50 docker-manage-demo
docker inspect docker-manage-demo
```

- `docker ps`：查看运行中的容器；加 `-a` 也显示已停止的容器。
- `docker logs --tail 50`：查看最近 50 行输出；加 `-f` 可持续查看，按 `Ctrl+C` 退出日志跟踪。
- `docker inspect`：查看容器配置、挂载、网络和状态；输出可能包含敏感信息，不要未经检查就分享。

后台容器如果立即退出，先用 `docker ps -a` 查看状态，再用 `docker logs 容器名` 检查主进程的输出。`-d` 只让仍在运行的进程转到后台，不会让已经结束的命令持续运行。

### 在运行中的容器执行命令

`docker exec` 会在**运行中的容器**里启动一个新进程。它不会替换容器主进程；精简镜像可能没有 `bash`，可以尝试 `sh`。

```bash
docker exec docker-manage-demo nginx -v
docker exec -it docker-manage-demo sh
```

第一条在容器中查询 Nginx 版本；第二条打开交互式 shell。输入 `exit` 返回主机，通常不会停止容器。

### 停止、重启与删除

- `docker stop`：请求容器内程序正常退出；超过等待时间后才强制结束。停止后容器仍保留。
- `docker start`：启动已有的停止容器；`docker restart`：重启已有容器。
- `docker rm`：删除已停止的容器。删除容器前先确认可写层中没有唯一且未备份的数据。

```bash
docker stop -t 30 docker-manage-demo
docker start docker-manage-demo
docker restart -t 30 docker-manage-demo
docker rm docker-shell-demo
```

`docker rm -f` 会强制停止并删除容器，可能中断服务。删除 PostgreSQL 容器不会自动删除命名卷 `pgdata`；不要运行 `docker volume rm pgdata`，除非确认其中的数据可以丢弃。

本章基于 [yeasy 和项目贡献者](https://github.com/yeasy/docker_practice)的《Docker 从入门到实践》第五章[启动](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.1_run)、[守护态运行](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.2_daemon.md)、[终止](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.3_stop.md)、[进入容器](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.4_attach_exec.md)、[删除](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.6_rm.md)和[本章小结](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/summary.md)整理改写，遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可；命令行为结合 [Docker CLI 官方文档](https://docs.docker.com/reference/cli/docker/container/)核对。
## 5 数据持久化

### 概念

容器的可写层跟随容器生命周期：容器停止或重启时通常保留，删除容器后会被删除。需要长期保存的数据应放在数据卷或绑定挂载中，并另外备份；`tmpfs` 只用于临时数据。

| 类型 | 存储位置 | 主要区别 | 作用 | 常见使用场景 |
| :--- | :--- | :--- | :--- | :--- |
| 数据卷（Volume） | Docker 管理的位置 | 生命周期独立于容器；删除卷前数据会保留 | 持久化并供容器复用数据 | 数据库、长期应用数据、容器间共享 |
| 绑定挂载（Bind Mount） | Docker 守护进程所在主机的指定路径 | 主机直接管理文件；依赖主机路径 | 在主机与容器间共享文件 | 开发代码、配置文件、日志 |
| `tmpfs` | 内存文件系统 | 临时存储；容器停止后数据消失 | 快速保存非持久化数据 | 缓存、会话数据、中间文件 |

### 5.1 数据卷

#### 5.1.1 概念

数据卷（Volume）是 Docker 管理的存储区，生命周期独立于容器。删除容器后，卷通常仍保留，可挂载给新容器继续使用。

挂载会把数据卷接到容器内的目录。Docker 不识别卷里的文件属于什么应用，只负责提供存储；应用决定写什么数据、写到哪个目录：

- **卷名**：例如 `demo-data`，用于让 Docker 找到这个卷。
- **容器内路径**：例如 `/data`，应用在这个目录读写数据。
- **Docker 主机上的存储位置**：Linux Docker Engine 通常显示为 `/var/lib/docker/volumes/demo-data/_data`，可用 `docker volume inspect demo-data` 查看。

例如，Redis 开启持久化后，会按自身配置把数据文件写入数据目录。只有把这个目录挂载到数据卷，Docker 才会通过该卷保存这些文件；如果 Redis 写到未挂载的目录，数据卷不会自动包含它们。

```bash
# 创建名为 demo-data 的数据卷
docker volume create demo-data

# 查看数据卷在 Docker 主机上的存储位置
docker volume inspect demo-data --format '{{.Mountpoint}}'
```

- Docker Desktop 通常把卷保存在其 Linux 虚拟机或 WSL 环境中，因此 `Mountpoint` 不一定是 Windows 文件管理器中可直接打开的路径。不要手动修改 Docker 管理的卷目录。
- **Compose 创建的数据卷通常带有项目名前缀**。更改项目名后，Compose 可能会使用另一个卷；需要沿用原数据时，应保持项目名和卷名一致。

#### 5.1.2 数据卷的特性

- 多个容器可以挂载同一个卷，修改通常能被其他容器看到；并发读写由应用负责协调。
- 卷中的数据不会写回镜像，也不会因为删除容器而自动删除。
- 数据经卷挂载路径直接读写，实际性能受卷驱动和宿主机文件系统影响；性能敏感场景应按工作负载实测。

#### 5.1.3 数据卷与容器存储层

| 存储位置 | 生命周期 | 适合保存 |
| :--- | :--- | :--- |
| 容器可写层 | 随容器；删除容器时一并删除 | 临时文件、可重新生成的数据 |
| 数据卷 | 独立于容器，直到卷被删除 | 数据库和其他重要应用数据 |

#### 5.1.4 常用命令

表格中的“卷名”“镜像名”等为占位内容，执行前替换为实际值。

| 用途 | 命令 |
| :--- | :--- |
| 创建数据卷 | `docker volume create 卷名` |
| 查看数据卷 | `docker volume ls` |
| 查看卷信息 | `docker volume inspect 卷名` |
| 挂载到容器 | `docker run --mount type=volume,source=卷名,target=/data 镜像名 命令` |
| 删除未使用卷 | `docker volume rm 卷名` |
| 清理未使用卷 | `docker volume prune` |

以下示例按创建查看、挂载读写和清理分组；执行前将占位名称替换为自己的练习值。

##### 创建与查看

```bash
docker volume create demo-data
docker volume ls
docker volume inspect demo-data
```

- `create` 创建数据卷；同名卷已存在时会复用，不会清空。
- `inspect` 中的 `Driver` 表示卷驱动，`Mountpoint` 是驱动提供的存储位置；容器内挂载到哪里可通过 `docker inspect 容器名` 查看，见上面的路径示例。

##### 挂载与读取

```bash
docker run --rm --mount type=volume,src=demo-data,dst=/data alpine:3.22 sh -c 'echo hello > /data/example.txt'
docker run --rm --mount type=volume,src=demo-data,dst=/data,readonly alpine:3.22 cat /data/example.txt
```

- `src` 是卷名，`dst` 是容器内路径；卷不存在时 Docker 会创建它。空卷首次挂载到镜像中的非空目录时，Docker 默认可复制该目录内容；不需要复制时可设置 `volume-nocopy`。
- `readonly` 表示只读；简写形式为 `-v demo-data:/data:ro`。
- `--mount` 键值明确，通常更易读；`-v` 更短。两者挂载数据卷时都会创建不存在的卷。

##### 适用场景

- **数据库数据**：把数据库的数据目录挂到卷；删除并重建容器时继续挂载同一卷。
- **多个容器共享文件**：读写容器挂载相同卷；确认应用支持并发访问。
- **配置或日志**：可放在卷中长期保留；如果需要直接从宿主机编辑，考虑绑定挂载。

##### 删除与清理

```bash
docker volume rm demo-data
docker volume ls --filter dangling=true
docker volume prune
```

- `volume rm` 删除指定的未使用卷；`volume prune` 默认清理未使用的匿名卷，`--all` 会把未使用的命名卷也纳入清理范围，详见 [Docker 官方命令说明](https://docs.docker.com/reference/cli/docker/volume/prune/)。
- 删除前先核对卷名并备份重要数据；“未使用”不代表数据没有价值，不要随意加 `-f`。
- `docker rm -v` 主要清理关联的匿名卷；不要把它当作删除命名卷的替代命令。

#### 5.1.5 备份与恢复

- 备份前停止所有写入该卷的应用；用临时容器只读挂载卷，并将归档写到宿主机目录。
- 恢复时使用新的空卷解压，检查文件和权限后再让应用使用。
- 重要数据应验证恢复结果；数据库优先使用数据库自身的一致性备份工具。完整命令见[第 9 章](#9-备份与迁移)。

#### 5.1.6 数据卷与绑定挂载

| 对比项 | 数据卷（Volume） | 绑定挂载（Bind Mount） |
| :--- | :--- | :--- |
| 管理方式 | Docker 管理 | 用户指定并管理宿主机路径 |
| 位置 | Docker 卷驱动管理的位置 | Docker 守护进程所在主机的指定路径 |
| 常见用途 | 生产数据、数据库文件 | 开发代码、配置文件、需要直接访问的文件 |
| 可移植性 | 通常较好 | 依赖主机目录结构 |
| 备份与迁移 | 需要通过 Docker 或临时容器处理 | 可用宿主机工具访问和复制 |

#### 5.1.7 常见问题

- 查看容器挂载：`docker inspect 容器名 --format '{{json .Mounts}}'`。
- 查看卷的驱动和位置：`docker volume inspect 卷名`；不要直接编辑 `Mountpoint` 下的文件。
- 跨主机迁移时，备份卷数据、传输归档，再恢复到目标主机的新卷；不要只迁移镜像。

### 5.2 绑定挂载（主机目录）

#### 5.2.1 什么是绑定挂载

绑定挂载（Bind Mount）把 **Docker 守护进程所在主机**上的文件或目录映射到容器。远程 Docker 的主机路径是远程服务器上的路径，不一定是运行 Docker 命令的电脑路径。挂载会遮住容器目标路径原有的内容，挂载前先确认目标路径。

#### 5.2.2 绑定挂载与数据卷

- 开发时同步代码、共享配置或直接读取日志，通常选绑定挂载。
- 数据库和生产环境的持久化数据，通常优先选数据卷。
- 绑定挂载依赖主机路径；数据卷由 Docker 管理，跨环境使用通常更方便。

#### 5.2.3 基本语法

`--mount` 写法更明确，主机源路径必须存在；`-v` 是简写，路径不存在时通常会在 Docker 主机上自动创建一个目录。

Linux/bash：

```bash
mkdir ./docker-bind-demo
docker run --rm --mount "type=bind,source=$(pwd)/docker-bind-demo,target=/data,readonly" alpine:3.22 ls -la /data
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Path .\docker-bind-demo
$bindPath = (Resolve-Path .\docker-bind-demo).Path
docker run --rm --mount "type=bind,source=$bindPath,target=/data,readonly" alpine:3.22 ls -la /data
```

`-v /主机绝对路径:/容器路径[:ro]` 是简写形式。使用前确认源路径和文件类型，避免路径写错后挂载到意外目录。

#### 5.2.4 使用场景

- **开发代码**：把主机代码目录挂入容器，保存文件后容器可读取更新。
- **配置文件**：只读挂载可以避免容器修改主机配置。
- **日志文件**：将容器生成的日志写入主机目录，便于查看和收集。
- **SSH 密钥等敏感文件**：只读只能阻止修改，不能阻止容器读取或泄露；不要轻易挂载。

#### 5.2.5 只读挂载

```bash
docker run --rm --mount "type=bind,source=/宿主机目录,target=/data,readonly" alpine:3.22 ls /data
```

只读挂载限制容器写入，但容器仍可读取文件；只挂载应用必需的最小范围。

#### 5.2.6 挂载单个文件

主机源文件必须存在。若编辑器通过“创建新文件并替换旧文件”的方式保存，容器可能仍看到旧文件；可检查挂载并重新创建容器，或改为挂载整个目录。

#### 5.2.7 查看挂载信息

```bash
docker inspect 容器名 --format '{{json .Mounts}}'
```

重点看 `Type`、`Source`、`Destination` 和 `RW`：分别表示类型、主机源路径、容器目标路径及是否可写。

#### 5.2.8 常见问题

- **路径不存在**：`--mount` 会报错；先在 Docker 守护进程所在主机确认目录或文件存在。
- **权限不足**：检查容器运行用户、UID/GID 和主机权限；只授予必需权限，不要盲目递归放宽权限或改用 root。
- **Docker Desktop 文件访问慢**：绑定挂载需要经过主机与 Linux 环境的文件共享；大量文件读写时，可比较数据卷或调整文件共享方案。

#### 5.2.9 最佳实践

- 开发代码和配置按需使用绑定挂载；配置优先只读。
- 生产持久化数据优先使用数据卷；只挂载应用实际需要的目录。
- 不要挂载主机根目录、Docker socket 或无关敏感目录。

### 5.3 tmpfs 挂载

#### 5.3.1 适用场景

`tmpfs` 把临时文件放在内存文件系统中，适合缓存、会话数据和短暂的中间文件；不适合需要持久化的数据。它要求 Linux 守护进程。

#### 5.3.2 基本用法

```bash
docker run --rm --mount type=tmpfs,dst=/cache,tmpfs-size=16777216 alpine:3.22 sh -c 'echo hello > /cache/example.txt && cat /cache/example.txt'
```

`tmpfs-size=16777216` 表示最多 16 MiB；简单场景也可写作 `--tmpfs /cache:size=16m`。

#### 5.3.3 注意事项

- 容器停止后，`tmpfs` 中的数据会消失；它不用于跨容器共享或跨重启缓存。
- 数据占用内存，设置大小不会增加容器的内存上限；按需限制大小。
- 系统可能使用交换空间，因此不能把 `tmpfs` 当作“绝不会写入磁盘”的安全保证。

#### 5.3.4 与数据卷、绑定挂载对比

| 类型 | 数据位置 | 容器停止后保留 | 常见用途 |
| :--- | :--- | :--- | :--- |
| 数据卷 | Docker 管理的位置 | 是，直到卷被删除 | 数据库、长期应用数据 |
| 绑定挂载 | Docker 主机指定路径 | 主机文件通常保留 | 开发代码、配置、日志 |
| `tmpfs` | 内存文件系统 | 否 | 临时缓存、中间数据 |

### 本章小结

1. **要长期保留**：优先选数据卷；需要从主机直接访问文件时选绑定挂载。
2. **只需临时存放**：可选 `tmpfs`，但容器停止后数据会消失。
3. **排查挂载**：使用 `docker inspect` 查看容器挂载，使用 `docker volume inspect` 查看卷信息。
4. **删除或迁移前**：先确认目标并备份；持久化不等于备份，清理未使用卷也可能删除仍有价值的数据。

常用数据卷命令：

```bash
docker volume create 卷名
docker volume ls
docker volume inspect 卷名
docker volume rm 卷名
docker volume prune
```

本节依据 [《Docker 从入门到实践》第 8 章：数据管理](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/08_data)及其[数据卷](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/08_data/8.1_volume.md)、[挂载主机目录](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/08_data/8.2_bind-mounts.md)、[tmpfs 挂载](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/08_data/8.3_tmpfs.md)、[本章小结](https://yeasy.gitbook.io/docker_practice/di-er-bu-fen-jin-jie-pian/08_data/summary.md)整理改写；原教程采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。

## 6 Docker Compose

### Compose 是什么

Docker Compose 用一个 YAML 文件描述并运行一组相关容器。它适合本地开发和单机多服务应用：把服务配置写进文件，再用 Compose 命令一起创建、启动和管理。

例如，下面的配置属于 `compose-demo` 项目，并声明了两个服务：

```yaml
name: compose-demo

services:
  web:
    image: nginx:stable-alpine
  db:
    image: postgres:18
```

- **服务（service）**：`web` 和 `db` 是服务名。每个服务下面写它要用什么镜像或如何构建，以及端口、环境变量、挂载等设置。服务是配置单位，不等同于容器。
- **容器（container）**：运行 `docker compose up` 后，Compose 根据每个服务的配置创建并启动容器。服务描述“要运行什么”，容器是“实际运行的实例”。
- **项目（project）**：示例里的顶层 `name: compose-demo` 指定项目名。Compose 把该项目中的服务、网络和数据卷作为一组来管理；运行 `docker compose up` 或 `down` 时，会一起操作这个项目。项目名不改变应用逻辑，但会参与 Compose 生成的资源名称；例如卷 `pgdata` 通常会命名为 `compose-demo_pgdata`。更改项目名后可能会使用另一个数据卷，因此数据库数据不会自动接上旧卷。未写 `name` 时，项目名通常取自目录名。

Dockerfile 用来构建前端和后端镜像；Compose 文件用来配置、连接和运行这些服务。两者的关系见第 8.3 节。

### 安装与检查

Docker Desktop 通常已包含 Compose。单独安装 Docker Engine 时，需要安装 Compose 插件。确认 Docker 服务已启动后，在终端执行：

```bash
docker compose version
```

显示版本信息表示命令可用。当前推荐使用带空格的 `docker compose`；旧项目可能还会看到连字符写法 `docker-compose`。

### 完整配置总览

#### 架构与项目目录

先看请求如何经过四个服务：

```mermaid
flowchart LR
    Browser[浏览器] -->|HTTP :8080| Nginx[Nginx 网关]
    Nginx -->|网页请求 :5173| Web[Web 前端]
    Nginx -->|/api 请求 :8000| Backend[Python 后端]
    Backend -->|数据库连接 :5432| DB[(PostgreSQL)]
```

这是通用教学模板，不是当前仓库可直接启动的项目。示例假设：前端在容器内监听 `5173`，Python 后端监听 `8000`，两个目录各有适用的 Dockerfile；需要先准备这些文件。

```text
compose-demo/
├── compose.yaml
├── .env
├── web/
│   └── Dockerfile
├── backend/
│   └── Dockerfile
└── nginx/
    └── default.conf
```

#### 准备环境变量和 Compose 文件

先在 `compose.yaml` 同一目录创建 `.env`：

```dotenv
POSTGRES_PASSWORD=local-dev-password
```

此值仅供本地练习；不要提交含真实密码的 `.env` 文件。

再创建 `compose.yaml`：

```yaml
services:
  web:
    build: ./web
    restart: unless-stopped

  nginx:
    image: nginx:stable-alpine
    ports:
      - "127.0.0.1:8080:80" # 只允许本机访问网关
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - web
      - backend
    restart: unless-stopped

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql+asyncpg://app:${POSTGRES_PASSWORD}@db:5432/appdb # db 是 Compose 服务名
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:18
    environment:
      POSTGRES_DB: appdb
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d appdb"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

volumes:
  pgdata: # 命名卷，容器重建后继续保留数据库文件
```

#### Compose 字段说明

先看层级：顶层 `services` 用来列出要运行的服务；每个服务下面的字段只配置该服务。顶层 `volumes` 用来声明项目管理的命名卷。

| 字段 | 在这份配置中的用途 |
| --- | --- |
| `build` | `./web` 和 `./backend` 是相对于 `compose.yaml` 所在目录的构建上下文；Docker 默认读取上下文目录中的 Dockerfile 来构建镜像。 |
| `image` | `nginx` 和 `db` 直接使用已有镜像，不需要在这两个服务下写 `build`。 |
| `ports` | `127.0.0.1:8080:80` 表示主机端口 `8080` 映射到容器端口 `80`，并限制为本机访问。 |
| `environment` | 把变量传入对应容器。`${POSTGRES_PASSWORD}` 先从同目录 `.env` 取值，再由 `environment` 显式传给数据库和后端；`.env` 本身不会自动把所有变量传入容器。 |
| `depends_on` | Nginx 的列表形式只控制先启动哪些容器；后端使用 `condition: service_healthy`，会等数据库健康检查通过后再启动。 |
| `healthcheck` | `test` 运行 PostgreSQL 镜像中的 `pg_isready -U app -d appdb`；命令成功表示数据库可接受连接。`interval` 是检查间隔，`timeout` 是单次等待上限，`retries` 是连续失败次数门槛。 |
| `restart` | `unless-stopped` 表示容器退出后自动尝试重启，除非用户主动停止。 |

##### 本配置中三处 `volumes` 的区别

数据库把文件写在容器里的数据目录。要让容器删除或重建后仍能找到这些文件，就要把这个目录接到持久化存储上。

先看 Compose 中与挂载有关的片段。这里只展示 `volumes`，省略了其他服务配置：

```yaml
services:
  nginx:
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
  db:
    volumes:
      - pgdata:/var/lib/postgresql

volumes:
  pgdata:
```

这两种挂载行的**右边都是容器内路径**，左边的来源不同：

- **命名卷**：`pgdata:/var/lib/postgresql`，按“卷名:容器内路径”读。`pgdata` 是 Docker 管理的卷名，`/var/lib/postgresql` 是 PostgreSQL 18 容器内的目录。
- **绑定挂载**：`./data:/var/lib/postgresql`，按“宿主机路径:容器内路径”读。`./data` 是电脑上的目录，相对于 `compose.yaml`；PostgreSQL 写入的数据会保存在这里。Nginx 的 `./nginx/default.conf:...` 也是绑定挂载。

顶层的：

```yaml
volumes:
  pgdata:
```

声明名为 `pgdata` 的数据卷。**它必须和服务挂载行左边的卷名一致**；这是卷的声明，不是另一个挂载点。运行 `docker compose up -d` 时，Compose 会自动创建尚不存在的卷，不用手动指定 Docker 主机上的路径。命名卷是 Docker 数据卷的一种。

容器内路径由镜像决定：Redis 使用 `/data`，PostgreSQL 18 使用 `/var/lib/postgresql`；两者可以各自挂载命名卷。PostgreSQL 18 的挂载路径见 [Docker 官方 PostgreSQL 镜像说明](https://hub.docker.com/_/postgres)。
Compose 创建的命名卷可用 `docker volume ls` 查看，卷名通常带项目名前缀。`docker compose down` 默认保留命名卷；`docker compose down -v` 会删除项目卷和其中的数据。

#### 服务职责与请求链路

按请求经过的顺序理解服务：浏览器请求先到 Nginx；网页请求由 Nginx 转给前端，API 请求转给 Python 后端；后端再连接 PostgreSQL。

##### Web 前端

**作用**：提供网页内容，供浏览器使用。

总配置中的 `web` 服务从 `./web` 构建。该目录需要有 Dockerfile，并启动一个在容器内监听 `0.0.0.0:5173` 的 Web 服务。总配置没有把 `5173` 发布到主机，所以浏览器通过 Nginx 访问前端；如果服务端口改变，也要同步改 Nginx 的上游地址。

##### Nginx 网关

**作用**：对外提供统一入口，并按 URL 路径把请求转给前端或 Python 后端。主机只访问 Nginx，其他容器通过 Compose 网络访问上游服务。

把下面内容保存为前面挂载的 `nginx/default.conf`：

```nginx
server {
    listen 80;

    # API 请求转给 Python 后端
    location /api/ {
        proxy_pass http://backend:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 其他路径交给前端服务
    location / {
        proxy_pass http://web:5173;
        proxy_set_header Host $host;
    }
}
```

- `listen 80`：监听 Nginx 容器内部端口 `80`；Compose 再把主机端口 `8080` 映射到这里。
- `location /api/`：匹配 API 路径并转给 `backend:8000`；`proxy_pass` 没有额外 URI 部分，原请求路径会传给后端。
- `location /`：处理其他路径并转给 `web:5173`。
- `proxy_set_header`：把原请求主机名和客户端地址传给上游服务。

`backend` 和 `web` 是 Compose 服务名，不要写成容器内的 `localhost`。前端请求路径、Nginx 的 `/api/` 前缀和后端 API 路由要一致。

##### Python 后端

**作用**：接收 Nginx 转发的 API 请求，并连接 PostgreSQL 读写数据。

后端镜像由 `./backend` 中的 Dockerfile 构建，应用需要监听容器内的 `0.0.0.0:8000`。数据库连接地址来自 `DATABASE_URL`：

```text
postgresql+asyncpg://app:${POSTGRES_PASSWORD}@db:5432/appdb
```

从左到右依次是数据库类型和驱动、用户名、密码、主机、端口、数据库名。`db` 是 PostgreSQL 的 Compose 服务名，`5432` 是容器端口；`+asyncpg` 表示 SQLAlchemy 使用 asyncpg 驱动。实际项目使用其他数据库库或驱动时，要按其格式调整连接地址和环境变量名。

Compose 会等数据库健康检查通过后再启动后端；应用仍应处理数据库启动失败或运行中断线的情况。

##### PostgreSQL 数据库

**作用**：保存后端需要持久化的关系型数据。

Compose 中数据库服务名是 `db`，镜像是 `postgres:18`。服务名供其他容器连接；后端连接 `db:5432`。数据库名、用户名和密码通过 `POSTGRES_DB`、`POSTGRES_USER`、`POSTGRES_PASSWORD` 提供，其中密码从同目录的 `.env` 读取。实际密码不要提交到共享仓库。

数据库默认不发布主机端口，因为后端在 Compose 网络内可直接连接 `db:5432`。若要用主机上的数据库客户端连接，可把以下片段添加到 `services.db` 下：

```yaml
ports:
  - "127.0.0.1:15432:5432"
```

这样主机客户端通过 `127.0.0.1:15432` 连接；容器之间仍使用 `db:5432`。数据库文件由前面说明的 `pgdata` 命名卷保存；`docker compose down` 默认保留数据，`docker compose down -v` 会删除项目卷。

#### 启动、验证与清理

等 `.env`、`compose.yaml`、`nginx/default.conf` 以及 `web/` 和 `backend/` 中需要的 Dockerfile 都准备好后，在 `compose.yaml` 所在目录按顺序执行：

```bash
docker compose config
docker compose up -d --build
docker compose ps
docker compose logs --tail 50 nginx
```

- `docker compose config`：解析并校验 Compose 配置；解析结果可能包含密码等变量值，不要随意分享。
- `docker compose up -d --build`：按需构建 `web`、`backend` 镜像，再创建并后台启动整组服务；`-d` 表示后台运行，`--build` 表示启动前构建镜像。
- `docker compose ps`：查看各服务容器状态；预期服务进入运行状态。
- `docker compose logs --tail 50 nginx`：查看 Nginx 最近 50 行日志；把 `nginx` 换成其他服务名可查看对应服务。

浏览器访问 `http://127.0.0.1:8080/` 验证网页。练习结束后，在同一目录清理容器和网络：

```bash
docker compose down
```

`docker compose down` 默认保留 `pgdata`；不要随意加 `-v`，它会删除 PostgreSQL 数据卷。

### 多服务通信与常见问题

Compose 会为项目创建默认网络。同一网络中的服务可通过服务名互相访问：Nginx 连接 `web:5173` 或 `backend:8000`，后端连接 `db:5432`。容器里的 `localhost` 指当前容器自身。

| 现象 | 检查方法 |
| --- | --- |
| 配置无法解析 | 在 Compose 文件目录运行 `docker compose config`，检查 YAML 缩进、字段位置和变量替换。 |
| 前端或后端镜像构建失败 | 检查 `build` 目录是否存在、Dockerfile 是否齐全，以及构建日志。 |
| 服务启动后退出 | 运行 `docker compose ps -a` 查看状态，再运行 `docker compose logs --tail 50 服务名` 查看日志。 |
| 主机访问不到网页 | 检查 Nginx 的 `ports`、主机端口占用、`default.conf` 挂载和日志。 |
| Nginx 返回 502 | 检查 `web`/`backend` 的服务名、容器端口、监听地址及启动日志。 |
| 后端连不上数据库 | 检查 `DATABASE_URL` 中的 `db:5432`、数据库健康状态和环境变量。 |

本章用通用服务目录和端口演示 Compose 结构，运行前需准备对应的前端和后端 Dockerfile。第 8 章保留实际项目的构建、Nginx 配置和多服务案例。

本章参考 [Docker Compose 官方文档](https://docs.docker.com/compose/)及 [Docker Compose 应用模型](https://docs.docker.com/compose/intro/compose-application-model/)整理。YAML 使用空格缩进；命令以 Docker Compose V2 为例。

## 7 网络与外部访问

### 端口映射与访问地址

- `-p 127.0.0.1:18080:80` 将本机 18080 端口映射到容器 80 端口；省略主机地址可能向外网暴露。
- 容器内的 `localhost` 指容器自身；同一用户自定义网络中的容器可通过名称通信。对外发布时，应用还需监听容器内可访问的地址。

![端口映射示意 1](../img/docker/image-20260325112410871.png)
![端口映射示意 2](../img/docker/image-20260325112634780.png)

### 主机防火墙和云服务器安全组

- 对外提供服务时，需要检查宿主机防火墙及云服务器安全组，只允许必要的端口和来源。
- 本文示例默认绑定回环地址。旧版 Docker 可能存在同网段访问回环发布端口的问题；应更新并结合防火墙、云安全组及实际网络验证，不把绑定地址当作唯一安全屏障。

### 数据库远程访问与安全注意事项

- 仅在确有需要时允许外部连接：优先 VPN 或隧道，限制来源 IP、端口和应用账号权限，并验证未授权来源无法访问。

例如，第 8 章的 MySQL 部署在远程服务器时，可从本机通过 SSH 隧道访问，而不必直接公开数据库端口：

1. 在本机 Linux/bash 或已安装 OpenSSH 的 Windows PowerShell 中执行，先将 `user@SERVER` 替换为服务器的登录账号和地址：

   ```bash
   ssh -L 13307:127.0.0.1:3307 user@SERVER
   ```

2. 保持 SSH 连接，在本机 MySQL 客户端连接 `127.0.0.1:13307`，使用第 8 章创建的业务账号。

如果必须直接开放远程端口，需要重新创建使用适当主机地址映射的容器，并检查 MySQL 监听地址、账号来源和权限、主机防火墙及云安全组；应启用 TLS，限制来源 IP，不开放 root 账号。

## 8 常见应用实践

本章不再按 Nginx、Redis、MySQL、Node.js 分别孤立演示，而是围绕一个本地后端项目逐步搭建完整运行环境：

```text
Windows 浏览器
      ↓
Nginx 容器（项目入口）
      ↓
后端项目容器
      ├── Redis 容器
      └── MySQL 容器（可选扩展）
```

本章命令默认在 Ubuntu-D 中执行；Windows 只用于打开浏览器或验证映射端口。示例假设后端容器监听 `0.0.0.0:8000`，实际端口和启动命令应按项目调整。

### 8.1 项目目标与整体架构

- **Nginx**：接收 Windows 浏览器请求，并反向代理到后端项目。
- **后端项目**：提供业务 API，使用 Compose 服务名访问 Redis 和 MySQL。
- **Redis**：提供缓存、会话或临时数据存储。
- **MySQL**：作为后续扩展，提供关系型数据存储。
- **Docker Compose**：统一管理项目、Nginx、Redis、Redis Insight 和 MySQL。

容器之间使用服务名通信：

- 后端连接 Redis：`redis:6379`。
- 后端连接 MySQL：`mysql:3306`。
- Nginx 连接后端：`app:8000`。
- Windows 访问 Nginx：`http://127.0.0.1:8080`。

容器内不要把其他服务写成 `localhost`；`localhost` 只表示当前容器自身。

### 8.2 项目目录与配置文件

建议把 Compose 文件放在项目根目录，而不是单独放在 `~/docker/redis`：

```text
my-project/
├── Dockerfile
├── .dockerignore
├── compose.yaml
├── .env
└── nginx/
    └── default.conf
```

创建目录：

```bash
cd /mnt/d/你的项目目录
mkdir -p nginx
```

- `cd`：进入本地项目根目录。
- `mkdir -p nginx`：创建 Nginx 配置目录。
- `compose.yaml`：声明所有服务。
- `.env`：保存密码等配置，不应提交到 Git。
- `Dockerfile`：描述后端项目如何构建成镜像。
- `.dockerignore`：排除不需要发送给 Docker 的文件，减少构建上下文和镜像风险。

创建 `.env`：

```bash
nano .env
```

写入基础配置：

```env
REDIS_PASSWORD=RedisDev_ChangeMe_2026
```

以后启用 MySQL 时，再补充：

```env
MYSQL_ROOT_PASSWORD=Replace_With_Strong_Root_Password
MYSQL_DATABASE=appdb
MYSQL_USER=app
MYSQL_PASSWORD=Replace_With_Strong_App_Password
```

查看隐藏的 `.env` 文件：

```bash
ls -la
```

### 8.3 Dockerfile 和 Docker Compose 的关系

Dockerfile 和 Docker Compose 不是二选一：Dockerfile 描述如何构建应用镜像，Compose 文件描述如何配置和运行应用服务。前者侧重“造镜像”，后者侧重“组织服务运行”。

- **Dockerfile（面向镜像构建）**：纯文本构建配方，通过 `FROM` 选择基础镜像，再按需复制代码、安装依赖和设置启动命令；使用 `docker build` 构建镜像。
- **Compose 文件（面向应用服务组合）**：使用 YAML 描述一个或多个服务，推荐文件名为 `compose.yaml`，也支持 `compose.yml`；旧项目还可能使用 `docker-compose.yaml` 或 `docker-compose.yml`。可配置镜像、端口、环境变量、数据卷、网络和服务依赖，例如把 Web 应用、数据库和缓存配置为不同服务。使用 `docker compose up` 启动，使用 `docker compose down` 移除容器和网络；数据卷默认保留。
- **两者如何配合**：`build` 指定构建上下文，默认使用其中的 `Dockerfile`；`image` 指定镜像名称。自有应用可用 `build` 构建，依赖服务可直接用 `image` 指定现成镜像；同时配置两者时，`image` 也可作为构建结果的名称。Compose 不会取代 Dockerfile。
- `depends_on` 可以声明服务依赖和启动顺序，但不保证依赖服务已经就绪；相关说明见第 6 章“Docker Compose”。

下面用一个独立示例说明：应用镜像由 Dockerfile 构建，缓存服务直接使用现成镜像。

Dockerfile：

```dockerfile
# 选择 Python 运行环境作为基础镜像
FROM python:3.12-slim
# 设置后续指令使用的工作目录
WORKDIR /app
# 复制依赖清单
COPY requirements.txt ./
# 构建镜像时安装项目依赖
RUN pip install --no-cache-dir -r requirements.txt
# 复制应用入口文件
COPY app.py ./
# 声明应用使用的容器端口，不会自动发布到宿主机
EXPOSE 8000
# 设置容器启动时运行的默认命令
CMD ["python", "app.py"]
```

Compose 文件：

```yaml
services:
   app:
      build: . # 以 Compose 文件所在目录为构建上下文，默认读取其中的 Dockerfile
      ports:
         - "127.0.0.1:8000:8000" # 仅在本机发布端口；应用需监听容器内的 0.0.0.0:8000
   cache:
      image: redis:7-alpine # 直接使用已有镜像，无需为该服务编写 Dockerfile
```

运行流程：

1. 在 `compose.yaml` 所在目录准备 Dockerfile、应用文件和依赖清单。
2. 执行 `docker compose up -d --build`：先构建配置了 `build` 的服务镜像，再创建并后台启动服务；`image` 指定的镜像会按需拉取。
3. 执行 `docker compose ps` 查看服务状态；结束练习时可执行 `docker compose down`。如需删除数据卷，必须另行确认，避免误删持久化数据。

参考资料：

- 官方文档：[Dockerfile 概述](https://docs.docker.com/build/concepts/dockerfile/)、[Docker Compose 应用模型](https://docs.docker.com/compose/intro/compose-application-model/)、[Compose Build 规范](https://docs.docker.com/reference/compose-file/build/)和[`docker compose up` 命令说明](https://docs.docker.com/reference/cli/docker/compose/up/)。
- 补充阅读：[Microsoft Learn：创建自定义容器映像](https://learn.microsoft.com/zh-tw/training/modules/intro-to-containers/4-create-custom-docker-image?ns-enrollment-type=learningpath&ns-enrollment-id=learn.architect-modern-apps#1)、[微软 Windows 容器 Dockerfile 指南](https://learn.microsoft.com/zh-hk/virtualization/windowscontainers/manage-docker/manage-windows-dockerfile#1)、[观测云：Docker Compose 与 Dockerfile 的区别](https://www.guance.com/learn/articles/question-388-docker-compose-dockerfile?gc_source=learn_log-management-hk)、[Docker Compose 中文说明](https://docs.docker.com.tw/get-started/docker-concepts/the-basics/what-is-docker-compose/#explanation)、[腾讯云开发者文章一](https://cloud.tencent.cn/developer/article/2443144)和[文章二](https://cloud.tencent.com.cn/developer/article/2545643?policyId=1003#1)。

### 8.4 Dockerfile：构建后端项目镜像

Dockerfile 的概念、常用指令和构建命令见第 3 章“使用 Dockerfile 构建镜像”。本节只说明后端项目接入当前运行环境时的要求：

1. 项目根目录存在 `Dockerfile`。
2. 应用监听 `0.0.0.0:8000`，不能只监听容器内的 `127.0.0.1`。
3. `CMD` 或 `ENTRYPOINT` 能够启动应用。

Node.js 项目示例：

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 8000
CMD ["npm", "run", "start"]
```

Python FastAPI 项目示例：

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

`.dockerignore` 示例：

```text
.git
.env
*.log
node_modules
__pycache__
```

`.dockerignore` 可以避免把 Git 历史、环境变量、日志和本地依赖发送到 Docker 构建上下文。密码等敏感信息不应写入 Dockerfile，也不应复制进镜像。

Dockerfile 与 Compose 的配合示例见本章“Dockerfile 和 Docker Compose 的关系”。

Node.js、Python 等技术栈的依赖安装和启动命令不同，应按项目实际情况选择对应示例。

### 8.5 Nginx：项目访问入口

Nginx 在 Docker 中通过官方镜像运行，不需要在 Ubuntu 中单独执行 `apt install nginx`。创建配置：

```bash
nano nginx/default.conf
```

写入：

```nginx
server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://app:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

- `listen 80`：监听 Nginx 容器内部的 HTTP 端口。
- `proxy_pass http://app:8000`：将请求转发给名为 `app` 的后端服务。
- `proxy_set_header`：把请求主机和客户端地址传递给后端。

### 8.6 接入 Redis

Redis 服务配置会放入同一个 `compose.yaml`：

```yaml
  redis:
    image: redis:7-alpine
    container_name: redis
    command:
      - redis-server
      - --appendonly
      - "yes"
      - --requirepass
      - "${REDIS_PASSWORD}"
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped

  redisinsight:
    image: redis/redisinsight:latest
    container_name: redisinsight
    ports:
      - "127.0.0.1:5540:5540"
    volumes:
      - redisinsight-data:/data
    depends_on:
      - redis
    restart: unless-stopped
```

- `6379`：Redis 默认端口。
- `--appendonly yes`：开启 AOF 持久化。
- `redis-data:/data`：保存 Redis 数据。
- `redisinsight`：提供可视化网页。

后端配置中使用：

```text
Redis Host: redis
Redis Port: 6379
Redis Password: .env 中的 REDIS_PASSWORD
```

不要在后端容器中使用 `localhost:6379`，因为那会指向后端容器自身。

验证 Redis：

```bash
source .env
docker compose exec -e REDISCLI_AUTH="$REDIS_PASSWORD" redis redis-cli ping
```

看到 `PONG` 表示 Redis 正常。Windows 浏览器访问 `http://localhost:5540`，Redis Insight 中连接 `redis:6379`。

### 8.7 接入 MySQL（后续扩展）

需要关系型数据库时，在 `compose.yaml` 中加入：

```yaml
  mysql:
    image: mysql:8.4
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: "${MYSQL_ROOT_PASSWORD}"
      MYSQL_DATABASE: "${MYSQL_DATABASE}"
      MYSQL_USER: "${MYSQL_USER}"
      MYSQL_PASSWORD: "${MYSQL_PASSWORD}"
    ports:
      - "127.0.0.1:3307:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    restart: unless-stopped
```

同时在文件末尾加入：

```yaml
volumes:
  redis-data:
  redisinsight-data:
  mysql-data:
```

- 容器内部连接 MySQL 使用 `mysql:3306`。
- Windows 客户端连接使用 `127.0.0.1:3307`。
- `mysql-data`：保存 MySQL 数据。
- 初始化环境变量只对空数据卷生效；修改密码不会自动重置已有数据库。

后端配置中填写：

```text
MySQL Host: mysql
MySQL Port: 3306
Database: appdb
User: app
Password: .env 中的 MYSQL_PASSWORD
```

不要向公网暴露 MySQL 端口，也不要让后端使用 root 账号作为日常业务账号。数据库备份见第 9 节。

### 8.8 使用 Compose 运行完整项目

在项目根目录创建 `compose.yaml`。基础版包含后端、Nginx、Redis 和 Redis Insight；需要 MySQL 时，按 9.6 加入 `mysql` 服务和 `mysql-data` 数据卷：

```yaml
services:
  app:
    build: .
    container_name: local-app
    environment:
      REDIS_URL: "redis://:${REDIS_PASSWORD}@redis:6379/0"
    expose:
      - "8000"
    depends_on:
      - redis
    restart: unless-stopped

  nginx:
    image: nginx:stable-alpine
    container_name: local-nginx
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    container_name: redis
    command:
      - redis-server
      - --appendonly
      - "yes"
      - --requirepass
      - "${REDIS_PASSWORD}"
    ports:
      - "127.0.0.1:6379:6379"
    volumes:
      - redis-data:/data
    restart: unless-stopped

  redisinsight:
    image: redis/redisinsight:latest
    container_name: redisinsight
    ports:
      - "127.0.0.1:5540:5540"
    volumes:
      - redisinsight-data:/data
    depends_on:
      - redis
    restart: unless-stopped

volumes:
  redis-data:
  redisinsight-data:
```

检查配置：

```bash
docker compose config
```

作用：检查 YAML 语法并展开 `.env` 变量。

启动项目：

```bash
docker compose up -d --build
```

- `up`：创建并启动服务。
- `-d`：后台运行。
- `--build`：先重新构建后端项目镜像。

查看状态：

```bash
docker compose ps
```

如果以后加入 MySQL，使用同一条 `docker compose up -d --build` 命令即可启动全部服务。`depends_on` 只控制启动顺序，不代表数据库已经完全就绪；后端应具备重试连接能力。

### 8.9 项目联调与验证

按以下顺序验证：

1. **访问项目入口**

   Windows 浏览器打开：

   `text
   http://127.0.0.1:8080
   `

2. **检查服务状态**

   `bash
   docker compose ps
   `

3. **检查 Nginx 日志**

   `bash
   docker compose logs --tail 50 nginx
   `

4. **检查后端日志**

   `bash
   docker compose logs --tail 50 app
   `

5. **检查 Redis**

   `bash
   source .env
   docker compose exec -e REDISCLI_AUTH="$REDIS_PASSWORD" redis redis-cli ping
   `

6. **检查 Redis Insight**

   Windows 浏览器打开 `http://localhost:5540`；在页面中使用 `redis:6379` 连接 Redis。

### 8.10 日常管理与问题排查

```bash
docker compose stop             # 停止服务
docker compose start            # 启动已有服务
docker compose restart nginx    # 重启 Nginx
docker compose logs -f          # 查看全部日志
docker compose down             # 删除容器和网络，保留数据卷
docker compose up -d --build    # 重新构建并启动
```

常见问题：

- **Nginx 返回 502**：检查 `app` 是否运行，以及应用是否监听 `0.0.0.0:8000`。
- **后端连接不上 Redis/MySQL**：容器内使用服务名 `redis`、`mysql`，不要使用 `localhost`。
- **提示没有 Compose 配置文件**：先执行 `cd` 进入包含 `compose.yaml` 的项目根目录。
- **镜像拉取超时**：检查 Docker daemon 的代理配置和 Docker Hub 网络。
- **端口被占用**：修改左侧宿主机端口，例如把 `8080:80` 改成 `18080:80`。
- **数据丢失**：不要随意执行 `docker compose down -v`；`-v` 会删除命名数据卷。

## 9 备份与迁移

### 镜像的保存与加载

完整镜像迁移使用 `save` 和 `load`：

```bash
docker save -o dockerfile-demo.tar local/dockerfile-demo:1.0
docker load -i dockerfile-demo.tar
```

将 tar 文件安全复制到目标主机后再执行 `load`。镜像不包含容器的可写层或挂载数据；重新创建容器时还要恢复端口、环境变量、网络和挂载配置。

### 容器导出、导入及其限制

`docker export` 将容器文件系统导出为 tar 快照；`docker import` 把快照导入为**新镜像**，不会自动恢复原容器。通常优先保留 Dockerfile、原镜像及独立的数据备份。

| 操作 | 保存内容 | 主要限制 |
| :--- | :--- | :--- |
| `docker save` / `docker load` | 选定镜像及其层、标签和镜像配置 | 不包含容器可写层或挂载数据。 |
| `docker export` / `docker import` | 容器文件系统快照，并导入为新镜像 | 不保留原镜像的层历史和完整配置，也不包含卷或绑定挂载的数据。 |

`export` 导出的归档可能包含容器可写层中的敏感文件，应限制访问。挂载遮盖的底层目录可能被导出，但挂载进来的数据需要单独备份。运行中的应用可能仍在写文件；需要一致性时应先停止写入，数据库应使用适合自身的一致性备份方式。

例如，导出第 8 章的 Nginx 容器并导入为新镜像。执行前先确认容器存在、`nginx-filesystem.tar` 不存在，且目标镜像标签未被其他镜像使用，避免覆盖文件或移动已有标签：

```bash
docker export -o nginx-filesystem.tar docker-nginx-demo
docker import nginx-filesystem.tar local/imported-nginx:1.0
docker image inspect local/imported-nginx:1.0
```

该 Nginx 容器中的网页目录是绑定挂载，导出的不是主机网页目录的内容。导入后的镜像不一定具备原镜像的启动命令、环境变量和其他配置；`docker image inspect` 可用于核对，必要时重新构建镜像或在导入时用 `--change` 设置支持的配置。

`docker import` 也可从标准输入读取快照。Linux/bash 示例，目标标签应事先确认未被使用：

```bash
cat nginx-filesystem.tar | docker import - local/imported-nginx-stdin:1.0
```

它还支持从 URL 读取归档；只使用可信来源，建议先下载、校验并确认内容，再从本地文件导入。若要从目录导入，需先将目录打包为 tar 再传给 `docker import`，并核对文件所有权和权限。不要把不可信归档用于创建运行环境。

本小节中的教程内容根据 [yeasy 和项目贡献者](https://github.com/yeasy/docker_practice)的《Docker 从入门到实践》[导出和导入](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/05_container/5.5_import_export.md)整理改写，遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可；挂载内容的导出行为参考 [Docker export 官方说明](https://docs.docker.com/reference/cli/docker/container/export/)。

### 数据卷与绑定目录的备份恢复

**数据卷备份与恢复：**

Docker 没有 `docker volume export` 或 `docker volume import` 命令。以下示例备份第 6 节创建的普通文件卷；先停止所有写入该卷的应用，在工作目录准备 `backup` 目录，并检查目标备份文件不存在，以免覆盖。

Linux/bash：

```bash
mkdir -p backup
docker run --rm --mount type=volume,source=docker-demo-files,target=/data,readonly --mount "type=bind,source=$(pwd)/backup,target=/backup" alpine:3.22 tar czf /backup/docker-demo-files.tar.gz -C /data .
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force -Path .\backup
$backupPath = (Resolve-Path .\backup).Path
docker run --rm --mount type=volume,source=docker-demo-files,target=/data,readonly --mount "type=bind,source=$backupPath,target=/backup" alpine:3.22 tar czf /backup/docker-demo-files.tar.gz -C /data .
```

将备份安全地复制到目标主机的 `backup` 目录，确认 `docker-demo-files-restored` 不存在，创建全新空卷并恢复。Linux/bash：

```bash
docker volume create docker-demo-files-restored
docker run --rm --mount type=volume,source=docker-demo-files-restored,target=/data --mount "type=bind,source=$(pwd)/backup,target=/backup,readonly" alpine:3.22 tar xzf /backup/docker-demo-files.tar.gz -C /data
docker run --rm --mount type=volume,source=docker-demo-files-restored,target=/data,readonly alpine:3.22 ls -la /data
```

Windows PowerShell：

```powershell
$backupPath = (Resolve-Path .\backup).Path
docker volume create docker-demo-files-restored
docker run --rm --mount type=volume,source=docker-demo-files-restored,target=/data --mount "type=bind,source=$backupPath,target=/backup,readonly" alpine:3.22 tar xzf /backup/docker-demo-files.tar.gz -C /data
docker run --rm --mount type=volume,source=docker-demo-files-restored,target=/data,readonly alpine:3.22 ls -la /data
```

- 不要将不可信的归档解压到卷中；恢复后应检查文件、权限和应用是否正常。绑定挂载需要单独备份宿主机文件。
- 数据库优先使用数据库自身的一致性备份工具；文件级备份必须先安全停止数据库或采用受支持的一致性快照方案，并验证恢复。
- 数据库备份可能包含敏感信息，需限制访问并妥善保存；文件级恢复还需考虑数据库版本及文件所有权。

**绑定目录备份与恢复：**停止写入后，可以使用宿主机工具复制文件。以下示例使用第 8 章的网页目录；先确认 `backup` 目录存在，且 `backup/nginx-site` 和 `nginx-site-restored` 不存在。

Linux/bash：

```bash
cp -a ./docker-nginx-site ./backup/nginx-site
cp -a ./backup/nginx-site ./nginx-site-restored
```

Windows PowerShell：

```powershell
Copy-Item -Path .\docker-nginx-site -Destination .\backup\nginx-site -Recurse
Copy-Item -Path .\backup\nginx-site -Destination .\nginx-site-restored -Recurse
```

恢复到目标主机后，在重新创建容器时把挂载源指向恢复后的目录，并检查文件内容和权限；跨系统复制时尤其要核对所有权和特殊文件。

### 为已有容器迁移数据

容器创建后不能直接添加挂载，需要用新配置重新创建容器。以下仅演示迁移**容器可写层中的普通文件**，不适用于数据库、`tmpfs`、容器内自行创建的挂载或伪文件系统。已有卷和绑定目录应根据其实际存储类型单独备份和迁移；数据库应采用自身支持的一致性备份方式。

下列 `old-app`、`/app/data`、`app-migrated` 和 `IMAGE:TAG` 是占位符，必须替换。本示例要求 Docker 客户端和守护进程能访问**同一主机目录**，例如本机 Linux 或已配置文件共享的 Docker Desktop；远程守护进程需先将数据安全传到其主机并核对路径，不能假定两端同名路径是同一目录。

执行前先检查旧容器是否会自动删除，以及源目录、其父级和子目录是否有挂载：

```bash
docker inspect old-app --format '{{.HostConfig.AutoRemove}}'
docker inspect old-app --format '{{json .Mounts}}'
docker inspect old-app --format '{{json .HostConfig.Tmpfs}}'
```

还需检查容器进程内部自行创建的挂载；仅凭上述 Docker 配置不能保证识别全部挂载。**只有确认自动删除为 `false`，且源目录不受这些挂载影响、属于可写层中的普通文件后，才能按下面的步骤停止容器。**如果容器设置了 `--rm`，停止时可能删除容器及其可写层；`tmpfs` 内容也会在停止时丢失。此时应先采用适合应用的在线一致性备份方案并验证可恢复，本示例不适用。

记录源文件的所有者、UID/GID 和权限以及应用运行身份，检查符号链接是否指向目录外、文件名及特殊文件能否在目标文件系统保留。目录外的链接目标需要单独备份，并确认在新容器中仍能访问；否则本示例不适用。停止服务前确认影响范围、备份并验证；停止所有写入者，并防止服务管理器在切换前重新启动。新容器还须保留原有的其他挂载、环境变量、网络、启动参数和不冲突的端口；完整 `docker inspect` 输出可能包含敏感信息，不要分享。

复制前确认工作目录中的 `migrated-data` 不存在、路径没有逗号，且工作目录只允许受信任用户访问；Windows 中还应检查目录 ACL。以下命令先创建新目录并停止容器；失败时不要继续复制。Linux/bash：

```bash
mkdir -m 700 ./migrated-data &&
docker stop old-app
```

Windows PowerShell：

```powershell
& {
   $ErrorActionPreference = 'Stop'
   New-Item -ItemType Directory -Path .\migrated-data -ErrorAction Stop | Out-Null
   docker stop old-app
   if ($LASTEXITCODE -ne 0) { throw '停止失败，请勿继续迁移。' }
}
```

`docker stop` 超时后可能强制终止进程，**停止成功不等于数据一致**。按应用要求预留足够的停止时间，并检查应用日志和退出状态，确认写入与缓冲刷新已完成；若无法确认，应保留现场并使用适合应用的一致性备份，不要继续。日志可能包含敏感信息。

确认应用已安全退出后，再复制文件。Linux/bash：

```bash
docker cp old-app:/app/data/. ./migrated-data/
```

Windows PowerShell：

```powershell
& {
   $ErrorActionPreference = 'Stop'
   docker cp old-app:/app/data/. .\migrated-data\
   if ($LASTEXITCODE -ne 0) { throw '复制失败，请勿继续迁移。' }
}
```

复制成功后对照源数据检查文件内容、数量、权限和 UID/GID。`docker cp` 默认按目标端设置所有者，不能假定与源文件相同；之后的 `cp -a` 只能保留中间目录当前的所有者。目标文件系统或用户命名空间可能无法保留原始属性，不兼容时应改用适合的迁移方式。按应用实际运行身份配置最小必要权限，不要简单地开放所有权限。

以下两种新容器的挂载方式**任选一种**；创建前确认容器名 `app-migrated` 未被占用，并补齐实际运行配置。

**方式一：绑定宿主机目录。**Linux/bash：

```bash
docker run -d --name app-migrated --mount "type=bind,src=$(pwd)/migrated-data,dst=/app/data" IMAGE:TAG
```

Windows PowerShell，确认复制与检查成功后：

```powershell
& {
   $ErrorActionPreference = 'Stop'
   $dataPath = (Resolve-Path .\migrated-data -ErrorAction Stop).Path
   docker run -d --name app-migrated --mount "type=bind,src=$dataPath,dst=/app/data" IMAGE:TAG
}
```

**方式二：使用新命名卷。**先用 `docker volume ls` 确认 `app-migrated-data` 不存在；如果已存在，必须换用新名称。同名卷已存在时，`docker volume create` 会复用它，而复制文件可能覆盖其中的数据。

```bash
docker volume create app-migrated-data
```

将刚复制的普通文件写入新卷。Linux/bash：

```bash
docker run --rm --mount "type=bind,src=$(pwd)/migrated-data,dst=/source,readonly" --mount type=volume,src=app-migrated-data,dst=/data,volume-nocopy alpine:3.22 cp -a /source/. /data/
```

Windows PowerShell：

```powershell
& {
   $ErrorActionPreference = 'Stop'
   $dataPath = (Resolve-Path .\migrated-data -ErrorAction Stop).Path
   docker run --rm --mount "type=bind,src=$dataPath,dst=/source,readonly" --mount type=volume,src=app-migrated-data,dst=/data,volume-nocopy alpine:3.22 cp -a /source/. /data/
   if ($LASTEXITCODE -ne 0) { throw '卷复制失败，请勿继续迁移。' }
}
```

确认复制成功并检查卷内文件、权限和 UID/GID 后，再创建新容器；以下命令适用于 Linux/bash 和 Windows PowerShell：

```bash
docker run -d --name app-migrated --mount type=volume,src=app-migrated-data,dst=/app/data,volume-nocopy IMAGE:TAG
```

`volume-nocopy` 避免空卷被镜像目标目录中的默认文件填充。最后检查文件内容、权限和 UID/GID，验证应用功能后再考虑处理旧容器。不要让多个实例同时写入同一份数据，也不要将两种挂载同时指向 `/app/data`。

### MySQL 备份的一致性注意事项

下面备份第 8 章的 `appdb`。先确认容器内 `/tmp/appdb-backup.sql` 和宿主机 `./appdb-backup.sql` 不存在，避免覆盖已有文件：

1. 在 Linux/bash 或 Windows PowerShell 中进入容器：

   ```bash
   docker exec -it docker-mysql-demo sh
   ```

2. 在容器内运行备份，按提示输入 root 密码；完成后输入 `exit` 退出容器：

   ```sh
   mysqldump -u root -p --single-transaction --databases appdb > /tmp/appdb-backup.sql
   exit
   ```

3. 在宿主机复制备份文件，并妥善保护：

   ```bash
   docker cp docker-mysql-demo:/tmp/appdb-backup.sql ./appdb-backup.sql
   ```

`--single-transaction` 主要保证 InnoDB 等事务表的一致性；备份期间避免结构变更，非事务表需要额外处理。确认备份可用后，应安全清理容器中的临时副本。

恢复时，先准备独立的空 MySQL 实例，确认版本兼容且目标数据可被写入；以下 `restore-mysql` 代表该目标容器，使用前必须替换为实际名称：

```bash
docker cp ./appdb-backup.sql restore-mysql:/tmp/appdb-backup.sql
docker exec -it restore-mysql sh
```

在目标容器内按提示输入 root 密码后恢复，再输入 `exit`：

```sh
mysql -u root -p < /tmp/appdb-backup.sql
exit
```

备份包含建库语句，恢复可能修改目标实例中的同名数据库；不要直接对生产实例执行，应先在隔离环境验证。

## 10 镜像仓库

### Docker Hub 基本使用

Docker Hub 可以用于查找、拉取和分发镜像。例如，拉取镜像使用 `docker pull alpine:3.22`。需要推送时，先准备有权限的仓库，将下面的 `your-docker-id` 替换为自己的 Docker Hub 用户名：

```bash
docker login
docker tag local/dockerfile-demo:1.0 your-docker-id/dockerfile-demo:1.0
docker push your-docker-id/dockerfile-demo:1.0
```

登录时按提示操作，不要把密码写进命令历史；推送会将镜像上传到对应仓库。

### 腾讯云 TCR：登录、标记、推送和拉取

腾讯云容器镜像服务（TCR）也可存储、分发镜像：

1. 在控制台创建或选择实例、命名空间和镜像仓库，获取实际仓库地址及登录方式。
2. 将下列尖括号及其中内容替换为控制台提供的信息；这些是命令格式，**不能原样执行**。
3. 在 Linux/bash 或 Windows PowerShell 中登录、标记、推送或拉取：

   ```bash
   docker login <仓库域名>
   docker tag local/dockerfile-demo:1.0 <仓库域名>/<命名空间>/<镜像名>:1.0
   docker push <仓库域名>/<命名空间>/<镜像名>:1.0
   docker pull <仓库域名>/<命名空间>/<镜像名>:1.0
   ```

- 登录时按提示输入凭据，不要把密码写进文档或命令历史；不同实例的域名和权限以控制台为准。
- 推送的是镜像，不包含容器运行时的挂载数据；数据应按第 9 节单独备份。

## 11 进阶入口与常见问题

### 镜像拉取失败、端口占用、容器退出等排查

- **无法连接 Docker**：确认 Docker Desktop 或 Docker Engine 已启动，并检查当前用户权限。
- **镜像拉取失败**：检查网络、代理、仓库地址和镜像标签；只使用可信的镜像源。
- **端口被占用**：更换主机端口，例如将 `8080:80` 改为 `8081:80`，并同步修改访问地址。
- **容器启动后退出**：先执行 `docker ps -a` 和 `docker logs <容器名>`，检查主进程、配置及挂载路径。
- **挂载后文件不见了**：检查主机路径是否存在，以及挂载是否遮住了容器内的原有目录。

### 官方文档与学习资料

- [Docker 从入门到实践：安装 Docker](https://yeasy.gitbook.io/docker_practice/di-yi-bu-fen-ru-men-pian/03_install)
- [Docker Desktop for Windows 安装说明](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Docker Desktop for macOS 安装说明](https://docs.docker.com/desktop/setup/install/mac-install/)
- [Docker Engine 安装说明](https://docs.docker.com/engine/install/)
- [Docker 数据卷](https://docs.docker.com/engine/storage/volumes/)
- [MySQL 官方镜像](https://hub.docker.com/_/mysql)
- [Docker Compose 官方文档](https://docs.docker.com/compose/)

