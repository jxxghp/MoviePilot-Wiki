---
title: 插件开发
description: 开发插件为MoviePilot添加功能
published: 1
date: 2026-12-02T00:00:00.000Z
tags:
editor: markdown
dateCreated: 2024-05-30T09:48:59.557Z
---

# 插件开发

MoviePilot 当前插件开发目标是 V3。完整开发合同统一维护在
`MoviePilot-Plugins` 仓库，Wiki 只提供入口，不复制目录、接口或映射清单，避免
多份文档内容不一致。

> 第一次开发插件，请从插件仓库的 [MoviePilot 插件开发指南（V3）](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) 开始。该指南覆盖开发环境、目录、最小骨架、生命周期、稳定 SDK、页面、事件、API、服务、测试和发布。
{.is-success}

## 专题文档

- 已有 V2 插件迁移、旧导入兼容、媒体身份或存量数据：
  [V2 插件迁移到 V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)
- 插件后端 API、Python HTTP 调用或 Vue 远程组件：
  [插件 API 专题](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md)
- 存储多实例、旧类型首项兼容、实例能力声明、文件事件与选择器：
  [存储多实例开发](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instances.md)、[公开仓库兼容扫描](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/storage-instance-audit-20261202.md)
- 官方插件仓目录、索引、版本、CI 和 Release：
  [仓库与发布指南](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Repository_Guide.md)
- 消息、定时服务、缓存、工作流、Agent、存储等具体能力：
  [插件常见问题](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/FAQ.md)
- Vue 模块联邦远程组件与前端宿主 SDK：
  [模块联邦指南](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/module-federation-guide.md)、[插件前端 SDK](https://github.com/jxxghp/MoviePilot-Frontend/blob/v3/docs/plugin-frontend-sdk.md)
- 移动端 App 插件容器、最小化悬浮胶囊、三端桌面小组件（预设形态与声明式自定义布局）及原生设备能力：
  [App 插件开发指南](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-development-guide.md)、[后端小组件协议说明](https://github.com/jxxghp/MoviePilot/blob/v3/docs/widgets.md)
- Vue 插件原生后台音频、实时频谱分析与状态栏/锁屏/正在播放小组件联动：
  [App 原生音频与状态栏播控指南](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/plugin-audio-and-status-bar-guide.md)

旧 `app.core.*`、`app.helper.*`、`app.utils.*` 等已登记导入在 V3 中仍可兼容；
Debug 模式会提示稳定 SDK 迁移路径。不要为消除警告复制宿主实现，具体处理按迁移
专题执行。

插件只依赖公开的 SDK、Host SPI 和 `get_api()` 注册合同。宿主内部的 API、Application、
Runtime、Adapter 拆分不会要求插件保留多份导出；已迁移的旧路径由宿主兼容层精确映射。
插件动态 API 不强制使用宿主 `{success, message, data}` 响应信封，Vue 远程组件使用的
公共 `pluginApi` 遇到非标准 `Response` 结构会原样交付给插件调用方。

## 发布插件

第三方插件仓库建议 fork
[MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins)，保留 V3 目录和
索引结构，通过 `PLUGIN_MARKET` 提供给用户；也可以向官方插件仓库提交 PR。

发布前必须按完整开发指南和仓库指南完成版本一致性检查、相关测试及真实 V3 宿主
加载验证。
