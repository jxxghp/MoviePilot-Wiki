---
title: 安装指引
description: 对比 Lite 和 V3 全功能版，选择适合的镜像与安装方式
published: 1
date: 2026-12-31T03:32:18.000Z
tags: 安装, V3, Lite
editor: markdown
dateCreated: 2024-05-30T09:48:38.889Z
---

# Lite 和 V3 全功能版怎么选？

Lite 是 V3 的轻量版，镜像更小，适合资源有限的 NAS。V3 全功能版适合需要内置智能助手、本地媒体库或浏览器仿真的用户。

两版都支持电影、剧集和音乐的搜索、订阅、下载、整理与刮削，也都能连接媒体服务器、发送通知、运行工作流和安装插件。

| 你想怎么用 | 推荐 |
| --- | --- |
| 自动追剧、补齐缺集，整理后刷新 Emby、Jellyfin 或 Plex | **Lite** |
| 给本地文件重命名、分类、刮削海报和简介 | **Lite** |
| 在 MoviePilot 的「本地媒体库」里直接索引和浏览影视文件 | **V3 全功能版** |
| 用外部客户端通过 [MCP](/mcp) 调用 MoviePilot API | **Lite** |
| 在 MoviePilot 内使用[智能助手](/agent) | **V3 全功能版** |
| 站点或插件依赖浏览器仿真，或需要镜像自带 FFmpeg、Rclone | **V3 全功能版** |

**用插件时先看依赖。** 例如，签到插件只需普通 HTTP 请求时可以用 Lite，必须启动浏览器才能签到时就选 V3 全功能版。拿不准常用插件需要哪些组件时，建议先选全功能版。

# Docker

> 推荐使用 Docker 安装。第一次部署，先按[快速上手](/quickstart)确定目录与配套服务，再选择下方的 Docker Compose 模板。V1、V2 模板仅为已有实例保留。
{.is-info}

- **Lite** 选「V3-Lite」，使用 `jxxghp/moviepilot-lite:latest`，无需挂载浏览器内核目录。
- **V3 全功能版** 首次安装推荐「V3-小白版」，单容器即可使用完整功能。「V3-全功能版」模板额外部署 PostgreSQL 和 Redis。两套模板使用同一个 `jxxghp/moviepilot-v3:latest` 镜像。

如需并行试用两版，请为每个实例分配不同的端口、配置目录和数据库。

使用 `docker run -itd` 命令安装时，请去除其中的 `#` 开头的注释行，以防报错。

> V3 兼容 V2 的配置和数据库数据，未使用 V3 变更合同的插件可直接复用；需要适配的插件应安装开发者提供的 V3 专用版本。从 V2 切换到 V3 无需迁移用户数据，保留原有 `/config` 映射和数据库配置即可。请先备份数据，将镜像更换为 `jxxghp/moviepilot-v3:latest`，重新拉取并重建容器；不能仅通过重启 V2 容器跨主版本升级。V3 完成数据库升级后不能直接换回 V2 镜像，回退方法见 [从 V3 降级回 V2](/upgrade#从-v3-降级回-v2)。详见 [V3 版本说明](/v3) 和插件仓库的 [V2 插件迁移到 V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)。
{.is-warning}

## docker-cli {.tabset}

### V3版本

V3 全功能版的 Docker 镜像提供虚拟显示、浏览器仿真、内建重启和代理缓存等功能。

V3 正式版镜像为 `jxxghp/moviepilot-v3:latest`，也可以将标签替换为具体的 `3.0.0` 等版本号。下例为全新安装路径；从 V2 切换时，将 `/moviepilot-v3/config` 替换为原 V2 配置目录即可复用数据。V3 全新启动不会预置管理员用户、密码或 API Key，首次访问 Web 地址时会进入初始化页面，填写管理员用户名、密码（需确认两次）并生成 API Key 后保存，再跳转到登录页面。

V3 停止时会依次关闭后台任务、插件和其他运行模块。建议为容器预留 `120` 秒优雅停止时间，避免 Docker 使用默认的较短等待时间强制终止仍在收尾的进程。

V3 镜像内置 supervisor，同时托管 Nginx 和后端进程。Web 内建重启由容器内 supervisor 完成，不需要映射
`/var/run/docker.sock`，也不依赖 Docker 的容器重启策略；`--restart always` 仅用于容器整体异常退出或主机重启后的恢复。

```shell
docker run -itd \
    --name moviepilot-v3 \
    --hostname moviepilot-v3 \
    --network bridge \
    -p 3000:3000 \
    -p 3001:3001 \
    -v /media:/media \
    -v /moviepilot-v3/config:/config \
    -v /moviepilot-v3/core:/moviepilot/.cloakbrowser \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    --stop-timeout 120 \
    --restart always \
    jxxghp/moviepilot-v3:latest
```

### V3-Lite

Lite 使用 `jxxghp/moviepilot-lite` 镜像，配置方式与 V3 相同，无需挂载浏览器内核目录。

```shell
docker run -d \
    --name moviepilot-lite \
    -p 3000:3000 -p 3001:3001 \
    -v /media:/media \
    -v /moviepilot-lite/config:/config \
    -e TZ=Asia/Shanghai \
    --stop-timeout 120 --restart always \
    jxxghp/moviepilot-lite:latest
```

### V2版本
```shell
docker run -itd \
    --name moviepilot-v2 \
    --hostname moviepilot-v2 \
    --network bridge \
    -p 3000:3000 \
    -p 3001:3001 \
    -v /media:/media \
    -v /moviepilot-v2/config:/config \
    -v /moviepilot-v2/core:/moviepilot/.cloakbrowser \
    -v /var/run/docker.sock:/var/run/docker.sock:ro \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    -e 'SUPERUSER=admin' \ #超级管理员用户名
    -e 'SUPERUSER_PASSWORD=你的初始登录密码' \ #超级管理员初始密码
    --restart always \
    jxxghp/moviepilot-v2:latest
```

### V1版本
```shell
docker run -itd \
    --name moviepilot \
    --hostname moviepilot \
    -p 3000:3000 \
    -v /media:/media \
    -v /moviepilot/config:/config \
    -v /moviepilot/core:/moviepilot/moviepilot/.cache/ms-playwright \
    -v /var/run/docker.sock:/var/run/docker.sock:ro \
    -e 'NGINX_PORT=3000' \
    -e 'PORT=3001' \
    -e 'PUID=0' \
    -e 'PGID=0' \
    -e 'UMASK=000' \
    -e 'TZ=Asia/Shanghai' \
    -e 'AUTH_SITE=iyuu' \
    -e 'IYUU_SIGN=xxxx' \
    -e 'SUPERUSER=admin' \
    -e 'API_TOKEN=建议大于16位的复杂字符串' \
    --restart always \
    jxxghp/moviepilot:latest
```

## docker-compose  {.tabset}

### V3-小白版

这是 V3 全功能版的单容器模板。它使用内置的 SQLite 数据库和缓存，不需要另外配置 PostgreSQL、Redis 或 Docker Socket。把下面内容保存为 `docker-compose.yml`，只需要先修改 3 个宿主机目录：

- `/media`：媒体库和下载目录的共同根目录。计划使用硬链接时，请让下载目录和媒体库都位于这个根目录下。
- `/moviepilot-v3/config`：保存配置、数据库和日志，不能删除。
- `/moviepilot-v3/core`：保存浏览器内核，避免容器重建后重复下载。

```yaml
services:
  moviepilot:
    stdin_open: true # 保持标准输入流打开
    tty: true # 分配伪终端
    container_name: moviepilot-v3 # 容器名称
    hostname: moviepilot-v3 # 容器主机名

    # 端口映射：宿主机端口:容器端口
    ports:
      - '3000:3000' # Web 页面，浏览器访问宿主机 3000 端口
      - '3001:3001' # API 接口

    # 目录映射：宿主机目录:容器内目录
    volumes:
      - '/media:/media' # 媒体库和下载目录
      - '/moviepilot-v3/config:/config' # 配置、数据库和日志
      - '/moviepilot-v3/core:/moviepilot/.cloakbrowser' # 浏览器内核

    # 基础环境变量
    environment:
      - 'NGINX_PORT=3000' # Web 页面端口
      - 'PORT=3001' # API 端口
      - 'PUID=0' # 运行用户 ID
      - 'PGID=0' # 运行用户组 ID
      - 'UMASK=000' # 新建文件权限掩码
      - 'TZ=Asia/Shanghai' # 时区

    restart: always # 容器退出或主机重启后自动启动
    stop_grace_period: 120s # 给 V3 足够时间完成退出清理
    image: jxxghp/moviepilot-v3:latest
```

在 `docker-compose.yml` 所在目录执行：

```shell
docker compose up -d
```

> 启动完成后，在浏览器打开 `http://宿主机IP:3000`。V3 首次启动会显示初始化页面，按页面提示创建管理员账号、设置密码并保存 API Key；模板中不需要填写 `SUPERUSER`、`SUPERUSER_PASSWORD` 或 `API_TOKEN`。以后更新镜像时执行 `docker compose pull && docker compose up --force-recreate -d`。如果修改了宿主机端口，访问地址中的 `3000` 也要改成对应端口。
{.is-info}

### V3-全功能版

此模板在 MoviePilot 外增加 PostgreSQL 和 Redis，适合有独立数据库维护需求的用户；普通新安装可以直接选择前一页签的单容器版本。先在同目录的 `.env` 中设置 `MOVIEPILOT_DB_PASSWORD`、`MOVIEPILOT_REDIS_PASSWORD` 两个不同的复杂密码；它们供 Compose 替换模板中的变量，不要提交到公开仓库。

示例固定使用 PostgreSQL 17 的数据目录布局。更换 PostgreSQL 主版本前须按数据库流程备份与迁移；V2 升级 V3 本身不要求更换数据库。已有用户应继续保留原配置映射、数据库连接和数据卷。

```yaml
services:
  moviepilot:
    image: jxxghp/moviepilot-v3:latest
    container_name: moviepilot-v3
    hostname: moviepilot-v3
    ports:
      - '3000:3000'
      - '3001:3001'
    volumes:
      - /media:/media
      - /moviepilot-v3/config:/config
      - /moviepilot-v3/core:/moviepilot/.cloakbrowser
    environment:
      NGINX_PORT: '3000'
      PORT: '3001'
      PUID: '0'
      PGID: '0'
      UMASK: '000'
      TZ: Asia/Shanghai
      DB_TYPE: postgresql
      DB_POSTGRESQL_HOST: postgresql
      DB_POSTGRESQL_PORT: '5432'
      DB_POSTGRESQL_DATABASE: moviepilot
      DB_POSTGRESQL_USERNAME: moviepilot
      DB_POSTGRESQL_PASSWORD: ${MOVIEPILOT_DB_PASSWORD:?Set_MOVIEPILOT_DB_PASSWORD}
      CACHE_BACKEND_TYPE: redis
      CACHE_BACKEND_URL: redis://:${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}@redis:6379/0
    restart: always
    stop_grace_period: 120s
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy

  postgresql:
    image: postgres:17
    restart: always
    environment:
      POSTGRES_DB: moviepilot
      POSTGRES_USER: moviepilot
      POSTGRES_PASSWORD: ${MOVIEPILOT_DB_PASSWORD:?Set_MOVIEPILOT_DB_PASSWORD}
    volumes:
      - /moviepilot-v3/postgresql:/var/lib/postgresql/data
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U moviepilot -d moviepilot']
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7.4
    restart: always
    environment:
      REDISCLI_AUTH: ${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}
    command: ['redis-server', '--save', '600', '1', '--requirepass', '${MOVIEPILOT_REDIS_PASSWORD:?Set_MOVIEPILOT_REDIS_PASSWORD}']
    volumes:
      - /moviepilot-v3/redis:/data
    healthcheck:
      test: ['CMD', 'redis-cli', 'ping']
      interval: 10s
      timeout: 5s
      retries: 5
```

Redis 密码嵌入连接 URL 时，如包含 `@`、`:`、`/` 等保留字符，应使用正确 URL 编码或通过独立 secret 配置连接串。PostgreSQL 与 Redis 不发布公网端口，同网络服务按名称连接。先检查 `docker compose config --quiet`，再执行 `docker compose up -d`。

数据库和缓存不是必装组件；迁移与备份分别见[数据库与缓存](/database)、[备份与恢复](/backup)。

### V3-Lite

与 V3 共用配置说明，无需挂载浏览器内核目录。将以下内容保存为 `docker-compose.yml`，按实际情况修改媒体和配置目录。

```yaml
services:
  moviepilot:
    image: jxxghp/moviepilot-lite:latest
    container_name: moviepilot-lite
    ports:
      - '3000:3000'
      - '3001:3001'
    volumes:
      - '/media:/media'
      - '/moviepilot-lite/config:/config'
    environment:
      - 'TZ=Asia/Shanghai'
    restart: always
    stop_grace_period: 120s
```

执行 `docker compose up -d` 后，打开 `http://宿主机IP:3000` 完成初始化。

### V2-全功能版
```shell
services:

  moviepilot:
    stdin_open: true
    tty: true
    container_name: moviepilot-v2
    hostname: moviepilot-v2
    ports:
     - '3000:3000'
     - '3001:3001'
    volumes:
      - '/media:/media' #媒体
      - '/moviepilot-v2/config:/config' #持久化配置
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser' #内核浏览器
      - '/var/run/docker.sock:/var/run/docker.sock:ro' #重启MP权限
      - '/tr/config/torrents:/torrents'  #TR种子位置
      - '/qbittorrent/data/data/BT_backup:/BT_backup' #QB种子位置
    environment:
      - 'NGINX_PORT=3000'
      - 'PORT=3001'
      - 'PUID=0'
      - 'PGID=0'
      - 'UMASK=000'
      - 'TZ=Asia/Shanghai'
      - 'SUPERUSER=admin'
      - 'SUPERUSER_PASSWORD=你的初始登录密码'
      - 'DB_TYPE=postgresql'
      - 'DB_POSTGRESQL_HOST=postgresql'
      - 'DB_POSTGRESQL_PORT=5432'
      - 'DB_POSTGRESQL_DATABASE=moviepilot'
      - 'DB_POSTGRESQL_USERNAME=moviepilot'
      - 'DB_POSTGRESQL_PASSWORD=pg_password'
      - 'CACHE_BACKEND_TYPE=redis'
      - 'CACHE_BACKEND_URL=redis://:redis_password@redis:6379'
    restart: always
    depends_on:
      postgresql:
        condition: service_healthy
      redis:
        condition: service_healthy
    image: jxxghp/moviepilot-v2:latest

  redis:
    volumes:
        - /volume1/docker/redis/data:/data
    image: redis
    command: redis-server --save 600 1 --requirepass redis_password
    healthcheck:
      test: ["CMD", "redis-cli", "--raw", "incr", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  postgresql:
    image: postgres
    restart: always
    environment:
      POSTGRES_DB: moviepilot
      POSTGRES_USER: moviepilot
      POSTGRES_PASSWORD: pg_password
    volumes:
    	# 仅 postgresql 18.0+ 及以上版本可用，根据版本二选一即可
      - /volume1/docker/postgresql:/var/lib/postgresql
      # 仅 postgresql 17.6 及以下版本可用，根据版本二选一即可
      #- /volume1/docker/postgresql/data:/var/lib/postgresql/data 
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U moviepilot -d moviepilot"]
      interval: 10s
      timeout: 5s
      retries: 5
  
	# 最后这个迁移数据库的    
  pgloader:
    image: dimitri/pgloader:latest
    volumes:
      - <MP配置文件路径>:/mp_config
    command: >
      pgloader 
      sqlite:///mp_config/user.db 
      postgresql://moviepilot:pg_password@postgresql:5432/moviepilot
    depends_on:
      postgresql:
        condition: service_healthy
```

### V2-纯净版
```shell
version: '3.3'
services:
  moviepilot:
    stdin_open: true
    tty: true
    container_name: moviepilot-v2
    hostname: moviepilot-v2
    network_mode: host
    volumes:
      - '/media:/media'
      - '/moviepilot-v2/config:/config'
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser'
      - '/var/run/docker.sock:/var/run/docker.sock:ro'
      
    environment:
      - 'NGINX_PORT=3000'
      - 'PORT=3001'
      - 'PUID=0'
      - 'PGID=0'
      - 'UMASK=000'
      - 'TZ=Asia/Shanghai'
      - 'SUPERUSER=admin' #超级管理员用户名
      - 'SUPERUSER_PASSWORD=你的初始登录密码' #超级管理员初始密码

    restart: always
    image: jxxghp/moviepilot-v2:latest
```

### V2-小白版
```shell
version: '3.3'
services:
  moviepilot:
    stdin_open: true  #是否打开标准输入流（交互模式），为 true 时容器可以保持运行并与用户交互
    tty: true  #是否分配伪终端，使容器的终端行为更像一个真实的终端
    container_name: moviepilot-v2  #容器的名称
    hostname: moviepilot-v2  #容器主机名
    
    # 网关设置
    network_mode: host  #内置的网关
    # networks:  #自定义网关
    #  - moviepilot  

    # 端口映射，当network_mode的值为 host 时，将失效
    # ports:
    	# 前端 UI 显示
      # - target: 3000  #容器内部端口设置为 3000
      #   published: 3000  #映射到宿主机的 3000 端口，允许外部访问
      #   protocol: tcp  #TCP 协议，可选udp
      # API 接口
      # - target: 3001  #容器内部端口设置为 3001
      #   published: 3001  #映射到宿主机的 3001 端口，允许外部访问
      #   protocol: tcp  #TCP 协议，可选udp

    # 目录映射：宿主机目录:容器内目录
    volumes:
      - '/media:/media'  #媒体库或下载库路径
      - '/moviepilot-v2/config:/config'  #moviepilot 的配置文件存放路径
      - '/moviepilot-v2/core:/moviepilot/.cloakbrowser'  #浏览器内核存放路径
      - '/var/run/docker.sock:/var/run/docker.sock:ro'  #用于获取宿主机的docker管理权，一般用于UI页面重启或自动更新
      
    # 环境变量：- '变量名=值‘
    environment:
      - 'NGINX_PORT=3000'  #UI页面的内部监听端口
      - 'PORT=3001'  #API接口的内部监听端口
      - 'PUID=0'  #设置应用运行时的用户 ID 为 0（root 用户）
      - 'PGID=0'  #设置应用运行时的组 ID 为 0（root 组）
      - 'UMASK=000'  #文件创建时的默认权限掩码，000 表示不限制权限
      - 'TZ=Asia/Shanghai'  #设置时区为上海（Asia/Shanghai）
      - 'SUPERUSER=admin'  #设置超级用户为 admin
      - 'SUPERUSER_PASSWORD=你的初始登录密码' #超级管理员初始密码
      - 'ADVANCED_MODE=false' #关闭高级模式，只显示简化设置项
      
    # 重启模式: 
    restart: always  #始终重启
    image: jxxghp/moviepilot-v2:latest
    
# 当使用内置网关时，可不启用
# networks:
#   moviepilot:  #定义一个名为 moviepilot 的自定义网络
#     name: moviepilot  #网络的名称


```

### V1版本
```shell
version: '3.3'

services:

    moviepilot:
        stdin_open: true
        tty: true
        container_name: moviepilot
        hostname: moviepilot
        networks:
            - moviepilot
        ports:
            - target: 3000
              published: 3000
              protocol: tcp
        volumes:
            - '/media:/media'
            - '/moviepilot/config:/config'
            - '/moviepilot/core:/moviepilot/.cache/ms-playwright'
            - '/var/run/docker.sock:/var/run/docker.sock:ro'
        environment:
            - 'NGINX_PORT=3000'
            - 'PORT=3001'
            - 'PUID=0'
            - 'PGID=0'
            - 'UMASK=000'
            - 'TZ=Asia/Shanghai'
            - 'AUTH_SITE=iyuu'
            - 'IYUU_SIGN=xxxx'
            - 'SUPERUSER=admin'
            - 'API_TOKEN=建议大于16位的复杂字符串'
        restart: always
        image: jxxghp/moviepilot:latest

networks:
  moviepilot:
    name: moviepilot
```

**相关说明：**
- `/media`为媒体文件目录，根据实际情况调整，需要注意的是，**如果你计划使用`硬链接`来整理文件，那么`文件下载目录`和整理后的`媒体库目录`只能映射一个根目录不能分开映射，否则将会导致跨盘无法硬链接。** 这是由docker的目录映射机制决定的，下面这些情况都会导致跨盘无法硬链接：
   1. 下载目录和媒体库目录分别属于两个不同的磁盘
   2. 下载目录和媒体库目录属于同一磁盘，但在两个不同的分区/存储空间/存储池中
   3. 下载目录和媒体库目录分别作为两个目录路径映射到docker容器中
- `/moviepilot/config`为配置文件、数据库文件、日志文件、缓存文件使用的文件目录，该目录将会存储所有设置和数据，需根据实际情况调整。
- `/moviepilot/core`为浏览器内核下载保存目录（**避免容器重置后重新下载浏览器内核**），需根据实际情况调整。
- 默认使用`3000`为WEB服务端口，`3001`为Api服务端口，可根据实际情况调整。
- V3 全新安装无需在 Docker 模板中填写 `SUPERUSER`、`SUPERUSER_PASSWORD` 或 `API_TOKEN`：首次访问 Web 地址会进入初始化页面，保存后才会写入管理员账号、密码和 API Key。V2、V1 的模板和首次启动配置方式保持不变；其它变量请根据 [配置参考](/configuration) 说明调整和补充。

# Windows

Windows环境下提供两种安装方式，推荐使用`安装版本`。

### 可执行文件版本
项目在编译时，将Python以及相关的代码打包到一个exe文件中使用，点击 [此处](https://github.com/jxxghp/MoviePilot/releases) 下载exe文件，双击运行后会自动生成`config`配置文件目录，以及`nginx`前端资源目录，正常运行后会操作系统任务栏会生成MoviePilot图标，输入`localhost:3000`可访问后端管理WEB。
- 如运行后无法正常解压，请使用**管理员权限**运行。
- 如被杀毒软拦截，则需要将运行目录加入**白名单**放行，因打包方式的原因有的杀毒软件会识判为病毒。
- **还需根据  [配置参考](/configuration) ，在 `Windows 系统属性 -> 高级设置 -> 环境变量`中添加认证等环境变量。**
- 由于该版本是预编译后再打包的方式，在功能上存在一定的限制，比如不支持`内建重启`、除`内置插件库`外不支持安装其它第三方插件库插件等。

### 安装版本
由 [Windows-MoviePilot](https://github.com/developer-wlj/Windows-MoviePilot) 项目提供，参考项目说明使用。

V2版本：https://github.com/developer-wlj/Windows-MoviePilot/tree/v2


# Synology套件
DSM7 添加套件源：https://spk7.imnks.com/ ，安装后通过`MoviePilot配置`入口，根据  [配置参考](/configuration) 进行配置使用。

该套件由套件源作者维护，如有问题需要向套件源维护方寻求帮助。


# 本地 CLI（macOS / Linux）

V3 本地 CLI 统一负责依赖、前端、资源、初始化与进程管理：

```shell
curl -fsSL https://raw.githubusercontent.com/jxxghp/MoviePilot/v3/scripts/bootstrap-local.sh | bash
```

当前要求 Python 3.14+ 与 uv 0.12.5+，安装器会尽量准备所需环境。依赖按 `uv.lock` 安装；前端默认选择后端声明的配套 Release；V3 站点资源安装到 `app/application/site/`，不再复制到 `app/helper`。

CLI 的 `setup --wizard` 可配置管理员、数据库、目录、站点、连接、通知与 AI 等项目，它与 Web 首次管理员初始化不同。

```shell
moviepilot status
moviepilot config path
moviepilot logs --stdio
moviepilot logs --frontend
```

默认配置目录在程序目录外：macOS 为 `~/Library/Application Support/MoviePilot`，Linux 为 `${XDG_CONFIG_HOME:-~/.config}/moviepilot`。升级、备份、开机自启与完整命令见[本地 CLI](/cli)。

# 源代码运行（开发调试）

如果你的目的是二次开发、插件开发或前端联调，请参考：

- [本地 CLI](/cli) 完成本地运行环境初始化
- [插件开发](/plugindev) 查看开发模式相关说明

不再推荐手工复制前端、资源和依赖后再分别启动多个项目；普通本地运行场景请优先使用 `moviepilot` CLI。

# 反向代理

需要域名、HTTPS 或外部回调时，按[域名与反向代理](/reverse-proxy)配置。外层代理通常指向 Web 3000 入口，并保留 `/api` 路径；搜索、日志、通知和助手流式响应需要关闭缓冲与共享缓存。

`APP_DOMAIN` 应与实际访问域名一致。通行密钥、Web Push、App 和回调的连接条件不同，配置后逐项验收。
