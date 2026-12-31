---
title: 官方 App 与 PWA
description: 手机、平板和电视端下载、TestFlight 与华为邀请测试、连接实例、通知与小组件
published: 1
date: 2026-12-31T04:42:11.484Z
tags: App, iOS, Android, HarmonyOS, 电视, PWA
editor: markdown
dateCreated: 2026-11-19T00:00:00.000Z
---

# 官方 App 下载与邀请测试

[MoviePilot-App](https://github.com/jxxghp/MoviePilot-App) 是连接自有 MoviePilot V3 实例的官方原生客户端。手机和平板可管理订阅、下载、文件和插件，也能浏览媒体库、播放影视和音乐。电视端侧重遥控器操作、选片播放、追剧日历和添加或取消订阅。实际功能取决于后端版本、账号权限和设备。

- [Apple TestFlight 邀请测试 *iPhone、iPad 和 Apple TV。先安装 TestFlight，再打开邀请。*](https://testflight.apple.com/join/zVmxyMuw)
- [华为 AppTest 邀请测试 *HarmonyOS NEXT 手机和平板。请用系统浏览器打开，点击「开始测试」。*](https://appgallery.huawei.com/link/invite-test-wap?taskId=461b2bdfda7037f76cb486aafe8d6bca&invitationCode=61xAmToGObM)
- [GitHub 正式发布包 *Android 手机、平板和 Android TV 可直接下载 APK。另提供未签名的 IPA 和 HAP。*](https://github.com/jxxghp/MoviePilot-App/releases/latest)
{.links-list}

邀请测试的名额、可用版本及支持设备以邀请页和设备上显示的内容为准。**鸿蒙智慧屏**请查看发布包中的电视版本，当前华为邀请页仅列出手机和平板。

## 如何选择安装包

| 设备 | 在发布页选择 |
| --- | --- |
| iPhone、iPad | iOS / iPadOS 17.4 及以上选 `ios-unsigned.ipa`，16 至 17.3.x 选 `ios-legacy-unsigned.ipa` |
| Apple TV | tvOS 17.4 及以上选 `tvos-unsigned.ipa` |
| Android 手机、平板 | Android 10 及以上选 `android-arm64-v8a.apk` 或 `android-universal.apk` |
| Android TV | Android TV 10 及以上选 `android-tv-arm64-v8a.apk` 或 `android-tv-universal.apk` |
| 鸿蒙手机、折叠屏、平板 | HarmonyOS NEXT 5.0 及以上选 `harmony-unsigned.hap` |
| 鸿蒙智慧屏 | 选 `harmony-tv-unsigned.hap` |

表中省略了文件名的产品名和版本号。Android 设备确认支持 ARM64 时可选 `arm64-v8a`，不确定时选对应平台的 `universal`。IPA 和 HAP 需要自行签名才能安装。各端差异见[设备要求与功能对照](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/platform-capabilities.md)。

只想使用网页，可在浏览器中打开实例地址，或通过「添加到主屏幕」使用 PWA。第三方客户端见[周边项目](/ecosystem)。

# 安装 iOS App

通过上方 TestFlight 邀请安装时，由 TestFlight 管理安装与更新。只有自行下载 IPA 时才需要以下步骤。

1. 在[发布页](https://github.com/jxxghp/MoviePilot-App/releases/latest)中选择适合系统版本的 IPA，按发布页的 SHA256SUMS 核对文件。
2. 使用自己的 Apple 账户，通过 SideStore、AltStore Classic、Sideloadly 或 Xcode 等工具签名安装，按工具提示完成信任、开发者模式与续签设置。
3. 升级时保持应用标识和签名方式一致。需要小组件时保留扩展与共享组。个人重签可能影响推送、通行密钥和小组件。

# 连接实例

1. 在手机或平板上输入设备能访问的 MoviePilot 实例地址。反向代理使用子路径时需保留完整路径。手机上的 `localhost` 指手机自身。
2. 使用该实例的账号登录。新实例可先按[快速上手](/quickstart)完成初始化。访问内网时允许 App 使用本地网络。
3. 有多台服务器时可保存多个地址。切换服务后，先核对当前实例和账号，再操作订阅、下载或文件。

## 电视端扫码登录

打开 Apple TV、Android TV 或鸿蒙智慧屏上的 MoviePilot，显示配对二维码。在已登录的手机 App 中打开「设置 → 连接电视端」，扫描电视上的二维码并确认授权。电视也可手动输入实例地址。找不到服务器时查看[局域网发现设置](/configuration)。

## 手机和平板的通行密钥

- App 原生通行密钥使用系统认证窗口。先用密码或 OTP 登录，在「设置 → 通行密钥」添加。新实例由管理员点击「启用当前地址」并核对入口后启用。原网页密钥可保留，但需要另建 App 密钥。
- 三端正式 App 统一关联 `movie-pilot.org`，账号、公钥和登录令牌仍属于自己的实例。普通自部署用户无需部署公共认证节点。正式签名及域名关联必须匹配，iOS 任意个人重签不能继承官方关联，Android 需可用的系统凭据提供方，HarmonyOS 原生认证需 6.0/API 20 以上。没有绑定过原生凭据时，登录页不显示通行密钥入口。

# 通知如何选择

App 内的通知中心显示实例消息。要在系统通知栏收到提醒，还需允许通知，并按平台完成设置。

- **iPhone、iPad** 通过 APNs 接收。签名要包含推送权限，免费个人签名无法使用原生推送。
- **鸿蒙手机、平板** 通过华为 Push Kit 接收，需使用具备推送能力的签名包。
- **Android 手机、平板** 由客户端按系统允许的前后台策略同步消息。收不到提醒时检查通知权限、后台活动和省电限制。

使用 AppPush 时，在实例的「设定 → 通知」启用 AppPush，选择消息类型和接收用户。确认 App 与实例使用同一个消息中心，完成设备注册后发送测试消息，在锁屏状态下核实是否送达。自建中心见[外部集成](/integrations)。

# 系统小组件

在系统桌面添加 MoviePilot 小组件或服务卡片，检查当前实例和账号授权。iOS 17 及以上使用 WidgetKit，Android 使用桌面微件，鸿蒙使用服务卡片。刷新时间受系统调度限制，内容过期时先打开 App 核对登录状态和上次更新时间。

# 常见问题

| 现象 | 先检查 |
| --- | --- |
| 离开家后连不上 | 保存的是内网地址，切换到手机可达的外网或 VPN 地址 |
| 提示证书错误 | HTTPS 证书是否有效、受设备信任且与域名匹配 |
| 电视扫码后无法连接 | 电视能否访问手机所选实例的地址和端口，二维码是否仍有效 |
| 通行密钥按钮不可用 | 实例是否启用、是否已绑定原生凭据、系统能力及应用签名，详见[原生通行密钥说明](https://github.com/jxxghp/MoviePilot-App/blob/v2/docs/design/passkey-authentication.md) |
| 没有原生通知 | 系统权限、应用签名、AppPush 渠道、消息中心与设备注册 |
| 找不到小组件 | 系统版本、扩展是否被重签工具移除、共享权限 |

PWA 与网页缓存问题见[故障排除](/troubleshooting)，具体客户端问题优先向对应仓库反馈。
