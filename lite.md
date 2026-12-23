---
title: MoviePilot Lite
description: 精简版功能、Docker 安装、升级与回退
published: 1
date: 2026-12-23T14:21:00.000Z
tags: Lite, Docker, 安装, 升级
editor: markdown
dateCreated: 2026-12-23T14:21:00.000Z
---

# 适合哪些用户

如果主要使用影视、音乐的搜索、订阅、下载、整理、刮削与媒体库联动，可以选 Lite。它基于 V3，使用独立的[后端](https://github.com/jxxghp/MoviePilot/tree/lite)和[前端](https://github.com/jxxghp/MoviePilot-Frontend/tree/lite)。需要智能助手、浏览器仿真、FFmpeg 或 Rclone 时，请使用[完整版](/install)。

| 功能 | Lite 的行为 |
| --- | --- |
| 影视与音乐 | 保留 A–Z/# 索引、音频标签、歌词和音乐订阅。没有 FFmpeg 转换；可选 AcoustID 指纹识别需自行提供兼容的 `fpcalc`。 |
| 站点 | 保留 HTTP、API、Cookie 手工录入和 CookieCloud。依赖浏览器执行脚本的登录或抓取不可用。 |
| 存储 | 保留本地、SMB、115、阿里云盘、OpenList、AList 和插件存储。没有内置 Rclone 和相应整理模式。 |
| 扩展 | 保留工作流、消息通知和插件市场。没有 Agent、LLM 和 MCP 接口。插件可自行安装依赖；仅提供 glibc 二进制或依赖已移除接口的插件可能无法运行。 |
| 界面 | Web 保留社区勋章，移除玻璃主题和 3D Logo。旧版原生客户端可能仍显示已移除的入口，请以 Lite Web 为准。 |

# 全新安装

支持 Linux amd64 和 arm64。将下面内容保存为 `compose.yaml`。将 `/media` 改成实际路径，确保下载器与 MoviePilot 看到一致的容器内路径。将 PUID、PGID 改成对配置和媒体目录有读写权限的用户和组。

```yaml
services:
  moviepilot-lite:
    image: jxxghp/moviepilot-lite:latest
    ports:
      - "3000:3000"
    volumes:
      - ./config:/config
      - /media:/media
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: Asia/Shanghai
    stop_grace_period: 120s
    restart: unless-stopped
```

```bash
docker compose up -d moviepilot-lite
docker compose ps moviepilot-lite
```

也可换用 `ghcr.io/jxxghp/moviepilot-lite:latest`。打开 `http://主机地址:3000` 初始化管理员和 API Key，再按[快速上手](/quickstart)验证一次手动入库。无需挂载浏览器目录或 Docker Socket。配置项见 [Lite 配置项索引](/lite-configuration)。

# 从完整版切换与回退

1. 先做[配置和数据库备份](/backup)，记录原镜像标签。检查 Rclone 目录、任务、工作流及依赖浏览器或 FFmpeg 的插件，先迁移或停用。
2. 停止旧实例。使用独立配置目录和数据库；要沿用数据，请先在副本上验证，外部 PostgreSQL 和 Redis 也应隔离。不要让两个实例同时处理同一批下载和文件。
3. 首次启动后检查站点、存储实例和路径映射。先手动搜索、整理一个文件，再开启自动任务。若同地址仍显示旧页面，关闭旧标签页，清除该站点的缓存和 Service Worker 后重新登录。
4. 回退时停止 Lite，使用原镜像和切换前的配置、数据库备份恢复。单独核对期间新增的下载记录和媒体文件，避免重复处理。

# 更新

- Web 只检查 `lite-v…` 正式版。点击升级先下载并校验后端和配套的 `dist-lite.zip`，确认重启后才替换。站点资源可单独更新。`MOVIEPILOT_AUTO_UPDATE=true` 负责检查和提醒，`MOVIEPILOT_UPDATE_DEV=true` 则在容器启动时跟踪 `lite` 分支。
- Python 依赖可以按需修复。启动和应用内升级不会安装浏览器内核或系统包。要更新基础镜像和系统库，请拉取并重建容器。固定版本时将 `latest` 换成已发布的数字标签，如 `3.3.9`。重建后程序以所选镜像版本为准。

```bash
docker compose pull moviepilot-lite
docker compose up -d --force-recreate moviepilot-lite
```

官方镜像按每个平台的压缩内容加解包层合计小于 500 MB 验收。配置、数据库、缓存、日志和用户安装的插件会额外占用磁盘；这也不是运行内存上限。
