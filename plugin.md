---
title: 插件
description: 使用丰富的插件功能
published: 1
date: 2026-12-14T13:54:15.320Z
tags: 
editor: markdown
dateCreated: 2024-06-11T22:35:11.803Z
---

# 插件市场

插件能力由官方与第三方仓库提供，实际可安装数量随主程序版本、代际索引、插件最低版本和已配置市场变化，以当前实例显示为准。

在插件市场设置中维护 `PLUGIN_MARKET`。下载与更新需要 MoviePilot 能访问 GitHub 与发布资产；公共访问受到平台限额时可配置自己的 GitHub Token。Token 是凭据，不要放进市场地址或公开截图。

插件市场仓库地址仅支持Github仓库`main`分支，多个地址使用`,`分隔，通过查看 [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins) 项目的fork，或者查看频道置顶了解更多第三方插件仓库。


> V3 会按代际索引与主程序版本选择兼容实现；并非所有 V2 插件都必须复制一份，但涉及已变更合同的插件需要专用适配。市场不显示时先检查来源、版本范围与代际索引，再联系作者，不要强行复制旧插件目录。
{.is-info}

> 插件开发者请从插件仓库的 [MoviePilot 插件开发指南（V3）](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/Plugin_Development.md) 开始。已有 V2 插件迁移、旧导入兼容、媒体身份和存量数据问题，再查看 [V2 插件迁移到 V3](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_Plugin_Adaptation.md)；API 与 Vue 远程组件另见 [插件 API 专题](https://github.com/jxxghp/MoviePilot-Plugins/blob/main/docs/V3_API_Response_Adaptation.md)。
{.is-info}

## 安装前查看使用说明

使用前端 v3.2.2 或更新版本，并将后端更新到包含此功能的版本后，打开插件市场详情，可在作者下方的「使用说明」信息项点击「查看文档」，先了解配置要求和注意事项；文档在新页面打开。切换安装来源后，说明入口也随所选仓库切换。

插件作者可在 `package.v3.json`、`package.v2.json` 或基础 `package.json` 的条目中声明可选字段：

```json
{
  "DemoPlugin": {
    "name": "示例插件",
    "version": "1.0.0",
    "plugin_readme": "https://example.com/docs/demo"
  }
}
```

`plugin_readme` 优先，也兼容 `homepage`、`project_url`；仅接受不含账号密码的 HTTP(S) 地址，最长 2048 字符。`author_url` 仍表示作者主页，不作为使用说明。

未声明时，宿主会在打开详情时按实际索引代际探测仓库 `main` 分支中的 `plugins.v3/<插件ID小写>/README.md`、`plugins.v2/<插件ID小写>/README.md` 或 `plugins/<插件ID小写>/README.md`。探测沿用 GitHub 代理配置，总超时 5 秒，结果缓存 5 分钟；文档不存在或请求失败时隐藏入口，不影响安装。本地来源仅显示显式声明的链接，不读取本地 README。

**官方插件库：**
- https://github.com/jxxghp/MoviePilot-Plugins

**可同步的公开插件仓库清单：**

<!-- plugin-market-repos:start -->
- https://github.com/jxxghp/MoviePilot-Plugins
- https://github.com/thsrite/MoviePilot-Plugins
- https://github.com/honue/MoviePilot-Plugins
- https://github.com/InfinityPacer/MoviePilot-Plugins
- https://github.com/dandkong/MoviePilot-Plugins
- https://github.com/Aqr-K/MoviePilot-Plugins
- https://github.com/AnjoyLi/MoviePilot-Plugins
- https://github.com/WithdewHua/MoviePilot-Plugins
- https://github.com/HankunYu/MoviePilot-Plugins
- https://github.com/baozaodetudou/MoviePilot-Plugins
- https://github.com/almus2zhang/MoviePilot-Plugins
- https://github.com/Pixel-LH/MoviePilot-Plugins
- https://github.com/lightolly/MoviePilot-Plugins
- https://github.com/suraxiuxiu/MoviePilot-Plugins
- https://github.com/gxterry/MoviePilot-Plugins
- https://github.com/hotlcc/MoviePilot-Plugins-Third
- https://github.com/boeto/MoviePilot-Plugins
- https://github.com/xiangt920/MoviePilot-Plugins
- https://github.com/yubanmeiqin9048/MoviePilot-Plugins
- https://github.com/loongcheung/MoviePilot-Plugins
- https://github.com/xcehnz/MoviePilot-Plugins
- https://github.com/imaliang/MoviePilot-Plugins
- https://github.com/wikrin/MoviePilot-Plugins
- https://github.com/DDSRem-Dev/MoviePilot-Plugins
- https://github.com/KoWming/MoviePilot-Plugins
- https://github.com/madrays/MoviePilot-Plugins
- https://github.com/aClarkChen/MoviePilot-Plugins
- https://github.com/justzerock/MoviePilot-Plugins
- https://github.com/Seed680/MoviePilot-Plugins
- https://github.com/DzAvril/MoviePilot-Plugins
- https://github.com/xijin285/MoviePilot-Plugins
- https://github.com/cqubioyj/MoviePilot-Plugins
- https://github.com/Hqyel/MoviePilot-Plugins-Third
- https://github.com/xiaoQQya/MoviePilot-Plugins
- https://github.com/mrtian2016/MoviePilot-Plugins
- https://github.com/andyxu8023/MoviePilot-Plugins
- https://github.com/Sinterdial/MoviePilot-Plugins
- https://github.com/4Nest/MoviePilot-Plugins
- https://github.com/baranwang/MoviePilot-Plugins
- https://github.com/luanyi143/MoviePilot-Plugins
- https://github.com/jianji112/MoviePilot-Plugins
- https://github.com/AWdress/MoviePilot-Plugins
- https://github.com/cyt-666/MoviePilot-Plugins
- https://github.com/jiangbkvir/MoviePilot-Plugins
- https://github.com/wio-ki/MoviePilot-Plugins
- https://github.com/bfjy2024/MoviePilot-Plugins
- https://github.com/ui-beam-9/MoviePilot-Plugins
- https://github.com/Mister-album/MoviePilot-Plugins
- https://github.com/ifsherlock/MoviePilot-Plugins
- https://github.com/clone-fan/MoviePilot-Plugins
- https://github.com/jun9100/moviepilot-multiratingsrecommend
- https://github.com/AshBearlt/MoviePilot-Plugins
- https://github.com/z2561221/MoviePilot-Plugins
- https://github.com/jinyuhao-886/MoviePilot-Plugins
- https://github.com/Fuck996/MoviePilot-Plugins
- https://github.com/shyblacktea/MoviePilot-Plugins
- https://github.com/milikii/MoviePilot-ProwlarrExtend
- https://github.com/cudamin/MoviePilot-Plugins
- https://github.com/singleton-altman/MoviePilot-Plugins
- https://github.com/morningstar-ski/moviepilot-zhuiju-helper
- https://github.com/jtcymc/MoviePilot-PluginsV2
- https://github.com/EWEDLCM/MoviePilot-Plugins
- https://github.com/mitlearn/MoviePilot-PluginsV2
- https://github.com/BrettDean/MoviePilot-Plugins
- https://github.com/odomu/MoviePilot-Plugins
- https://github.com/zyt0339/MoviePilot-Plugins
- https://github.com/TorrenKt/MoviePilot-Plugins-TSLM
- https://github.com/LXT-A-X/MoviePilot-Plugins
- https://github.com/zhwejjjj/MoviePilot-Plugins
- https://github.com/xlmc/MoviePilot-Plugins
- https://github.com/LunaticXJ/MoviePilot-Plugins
- https://github.com/JinxJie/MoviePilot-Plugins
- https://github.com/SAGIRIxr/MoviePilot-Plugins
- https://github.com/irab-liu/MoviePilot-Plugins
- https://github.com/changzhanghs/MoviePilot-Plugins
- https://github.com/q10710/MoviePilot-Plugins
- https://github.com/mtno1/MoviePilot-Plugins
- https://github.com/GuanAllen/MoviePilot-Plugins
- https://github.com/zkmydgth/MoviePilot-Plugins
- https://github.com/sanqianxingluo/MoviePilot-Plugins
- https://github.com/SuCorine/MoviePilot-Plugins
- https://github.com/liclown2020/MoviePilot-Plugins
- https://github.com/anorl/MoviePilot-Plugins
- https://github.com/strongrexue/MoviePilot-Plugins
- https://github.com/ranzhigg/MoviePilot-Plugins
- https://github.com/ACE-830/MoviePilot-Plugins
- https://github.com/qingyukb/MoviePilot-Plugins
- https://github.com/FlameSky-S/MoviePilot-Plugins
- https://github.com/KingNuoNuo/MoviePilot-Plugins
- https://github.com/pipi20xx/MoviePilot-Plugins
- https://github.com/dramafan2026/MoviePilot-Plugins
- https://github.com/yyhoworks/MoviePilot-Plugins
- https://github.com/demigody/MoviePilot-Plugins
- https://github.com/hbq0405/MoviePilot-Plugins
- https://github.com/chens-hi/MoviePilot-Plugins
- https://github.com/po9873/MoviePilot-Plugins
- https://github.com/zoom521241/MoviePilot-Plugins
- https://github.com/XGxin/MoviePilot-SiteHealthGuard
- https://github.com/JontyLee/MoviePilot-Plugins
- https://github.com/ReelCoreHQ/moviepilot-plugin-colapt
- https://github.com/Board-King/MoviePilot-ViewingAssistant-Market
- https://github.com/Smart-zsw/MoviePilot-Plugins
- https://github.com/workroom2008/MoviePilot-Plugins
- https://github.com/bonnyandsky/MoviePilot-Plugins
- https://github.com/chenlu964/MoviePilot-Plugins
- https://github.com/w-kun/MoviePilot-Plugins
- https://github.com/wangtao6616-gif/MoviePilot-Plugins-XIGUA
- https://github.com/BigRiceFrog/mp_plugins
- https://github.com/htian89/MoviePilot-Plugins
- https://github.com/reaweflow/MoviePilot-Plugins
- https://github.com/Zuomeng00/VarietyPilot
- https://github.com/warzook/MoviePilot-Plugins
- https://github.com/EkkoG/MoviePilot-Plugins
- https://github.com/wylyeak/MoviePilot-MediaLibraryCleanup
- https://github.com/Vivitoto/MoviePilot-Plugins
- https://github.com/chendouzi111/MoviePilot-Plugins
- https://github.com/hanshaojie18/MoviePilot-Plugins
- https://github.com/CHANTXU64/MoviePilot-Plugins
<!-- plugin-market-repos:end -->

以上清单可在插件市场设置中点击“同步 Wiki”自动合并到本地配置。同步时会与本地已有仓库去重，保留本地顺序并追加 Wiki 中新增的公开仓库。

# 插件安装/升级

插件市场、插件安装/升级等需要多次访问Github，需要保障良好的网络连接才能顺畅安装和使用插件。
- 配置`GITHUB_TOKEN`可以提升Github Api的访问次数限制，避免触发限流。
- 配置`GITHUB_PROXY`可以使用加速站下载Github插件文件。
- 配置`PIP_PROXY`可以镜像站下载插件所需要的依赖包。
- 配置`代理服务器`或者将MoviePilot接入代理网络可以大大提升Github的连通性。

详情参见 [配置参考](/configuration) 相关变量说明。

## V3 Release 插件的下载与安装方式

后端更新到包含此功能的版本后，声明 `release: true` 的插件默认优先安装 Release ZIP。配置 `GITHUB_PROXY` 时，资产先通过镜像下载公开的 `github.com/.../releases/download/...` 地址；镜像请求不携带 GitHub Token 或 Cookie。镜像连接失败、返回 HTTP 错误或非 ZIP 内容时，回退原资产 API，使用原有仓库 Token，并遵循 `PROXY_HOST` 的 HTTP 代理配置；未配置 HTTP 代理时直连。

Release 元数据等普通 GitHub API 请求继续使用原有 Token 与 HTTP 代理/直连，不套用静态文件镜像。镜像须支持 GitHub Release 下载；仅支持 raw 文件的镜像不一定能加速发布包。私有资产无法匿名从镜像读取时，仍通过带令牌的原资产 API 下载。

可通过环境变量或 `/config/app.env` 配置以下选项：

- `PLUGIN_INSTALL_FROM_RELEASE=false`：默认安装和更新直接使用当前索引文件列表，省去 Release 尝试。默认值为 `true`；手动选择历史版本时仍按所选 Release 安装，失败不会回退成当前版本。
- `PLUGIN_RELEASE_TIMEOUT=10`：将 Release 元数据和资产每个出口的请求超时设为 10 秒；默认 30 秒，允许 1 至 300 秒。多个出口和后续文件列表仍各自执行，这不是整个安装过程的总时限。

当前索引的 Release 安装失败时仍会回退文件列表。配置说明详见 [插件相关配置](/configuration#插件)。

# 插件数据和仪表板

部门插件支持展示数据，点击插件后可查看**插件数据页面**；部分插件支持显示**仪表板组件**，启用插件后可在仪表板中开启使用。

# 常用插件介绍

- `配置中心`：针对未开放WEB UI的可通过配置文件配置的变量提供图形化配置界面。`v2.0+已内置几乎所有的配置项`
- `站点数据统计`：统计和展示站点的上传量、下载量、分享率、保种量等数据。`v2.0+已内置此功能`
- `目录监控`：监控文件夹，文件夹内有新增文件时自动整理到媒体库。`v2.0+已内置此功能`
- `站点自动签到`：自动完成站点签到或者模断登录站点，避免长时间未登录被封禁。
- `豆瓣想看`：豆瓣加入想看后自动订阅搜索和下载。
- `豆瓣榜单订阅`：关注豆瓣榜单，媒体库不存在的自动添加订阅。
- `媒体库服务器通知`：媒体库服务器发生入库、插入等事件时发送通知。
- `媒体库服务器刷新`：文件整理完成后，通知媒体库软件立即刷新。
- `ChatGPT`：使用ChatGPT增强资源识别。
- `IYUU自动辅种`：无需安装IYUUAutoSeed客户端实现自动辅种。
- `MoviePilot更新推送`：自动更新MoviePilot到最新版本。


更多精彩，插件市场等你发现！

# 使用与排查顺序

1. 安装前先读使用说明，确认适用主程序、外部服务、权限与依赖。
2. 安装后保存该插件配置，再启用并做一次小范围验证。安装完成不代表外部服务已经连接。
3. 远程组件页面异常时，区分插件后端状态、前端资源与模块联邦问题，保留插件和主程序日志。
4. 插件引起启动异常时，先用[安全模式](/doctor)恢复入口，再定位具体插件。
5. 重装、卸载或迁移前备份插件配置、文件数据与独立数据库，见[备份与恢复](/backup)。

插件在宿主运行环境执行代码，选择可信作者和仓库；不要因为在公开清单中出现，就认为已经覆盖所有版本与数据安全场景。开发与贡献入口见[插件开发](/plugindev)。
