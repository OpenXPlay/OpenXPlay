---
# SPDX-FileCopyrightText: 2026 OpenXPlay.org
# SPDX-License-Identifier: CC-BY-4.0
# Created by riko chen on 2026-10-17
layout: home
title: OpenXPlay：车机装不了软件，也能用 CarPlay
titleTemplate: false
description: OpenXPlay 让无法安装应用的安卓车机也能显示 iPhone CarPlay，通过车机自带的浏览器、Carlink、CarLife 或投屏接收功能显示。可以用 OpenXPlay iPhone App 直连，也可以由安卓手机或小型 Linux 设备作中继。开源项目。
hero:
  name: OpenXPlay
  text: 车机装不了软件，也能用 CarPlay
  tagline: 用 OpenXPlay iPhone App 直连，或用一部安卓手机、一个 UFI003 随身 Wi-Fi 作中继，iPhone 的 CarPlay 就能显示在车机自带的浏览器里。车机上什么都不用装。
  actions:
    - theme: brand
      text: 开始使用
      link: /zh/quick-start
    - theme: alt
      text: 检测我的车机
      link: /zh/check
    - theme: alt
      text: iPhone 直连
      link: https://openxplay.com
featuresTitle: 三步用上 CarPlay
features:
  - title: 检测车机
    details: 在车机浏览器中打开 openxplay.org/zh/check，看看它能否显示 CarPlay。
    link: /zh/check
    linkText: 开始检测
  - title: 选择方案
    details: 用 OpenXPlay iPhone App 直连，或者在安卓手机、UFI003 随身 Wi-Fi 上准备中继。
    link: /zh/quick-start
    linkText: 选择方案
  - title: 上车连接
    details: 在车机浏览器中打开 iPhone App 或中继显示的地址，轻触一下屏幕即可开始。
    link: /zh/quick-start
    linkText: 查看教程
---

## iPhone 直连（公测） {#iphone-app}

OpenXPlay iPhone App 让 iPhone 直接把 CarPlay 显示到车机上，不需要中继。直连方案很受车主欢迎，所以我们为它单独开了一个网站：**[openxplay.com](https://openxplay.com)**，那里有[车型兼容情况](https://openxplay.com/cars)和[使用教程](https://openxplay.com/start)。

App 目前正在公开测试：用 iPhone 相机扫描下方二维码，或在 iPhone 上打开 [openxplay.com](https://openxplay.com) 加入。

<figure class="oxp-figure is-qr">
  <a href="https://openxplay.com"><img src="/iphone-app-qr.svg" width="37" height="37" loading="lazy" decoding="async" alt="加入 OpenXPlay iPhone App TestFlight 公测的二维码"></a>
</figure>

## 开始前需要准备 {#requirements}

<div class="oxp-checklist">

- **支持 CarPlay 的 iPhone**。
- **iPhone App 或一台中继**：[OpenXPlay iPhone App](#iphone-app) 直连；中继可以是 Android 8.0 及以上的安卓手机，或 UFI003 随身 Wi-Fi。
- **Apple 配件（MFi）身份**：通常是两个文件，需要由你自行提供，项目不附带。[了解更多](/zh/quick-start#mfi-identity)
- **车机浏览器**：需要支持 WebCodecs 视频解码，可以[先检测](/zh/check)。

</div>

## 适合谁 {#who-it-is-for}

OpenXPlay 主要面向**无法在车机上安装第三方软件、但希望使用 CarPlay 的车主**。它不会修改车机系统：接收和连接由 iPhone App 或中继完成，CarPlay 通过车机已有的入口显示。

| 你的车机 | 适合的方案 |
| --- | --- |
| 无法安装应用 | **OpenXPlay**：由 iPhone App 或中继承接相关能力，借助车机已有的浏览器、Carlink、CarLife 或投屏接收功能显示 CarPlay。 |
| 可以安装应用 | **[DiPlay](https://github.com/shihabal3amri/DiPlay)**：在兼容的安卓车机上安装应用，由车机直接接收并显示 CarPlay。 |

想知道它具体怎样工作、支持哪些车机入口，请看[工作原理](/zh/how-it-works)。

## 常见疑问 {#questions}

::: details 车机上需要安装什么吗？
不需要。接收和连接都由 iPhone App 或中继完成，车机只用它已有的浏览器、Carlink、CarLife 或投屏接收功能，也不会修改车机系统。
:::

::: details 免费吗？
免费。软件以 AGPL-3.0 开源。要正常使用，还需要一个由你自行提供的 Apple 配件（MFi）身份。详见[许可证](/zh/licensing)。
:::

::: details 我的车机能用吗？
关键在于车机浏览器：它需要支持 WebCodecs 视频解码。在车机浏览器中打开[检测车机](/zh/check)就能知道；实测过的车机列在[车机资料](/zh/head-units)中。
:::

::: details 会把我的数据发到别处吗？
OpenXPlay 通过本地连接工作：视频、音频和触控经蓝牙、Wi-Fi 或 USB 在 iPhone、中继（如果使用）和车机之间传输，网页接收端由 iPhone App 或中继自己提供。详见[常见问题](/zh/faq#data)。
:::

更多问题见[常见问题](/zh/faq)；遇到连接、画面或声音的问题，请看[故障排查](/zh/troubleshooting)。

## 加入交流群 {#join}

分享车机适配情况、反馈问题，或参与测试与开发：QQ 交流群 **1095235109**，另有微信群、[Discord](https://discord.gg/7RJbA8zsU) 和 Telegram 频道 [@openxplay_official](https://t.me/openxplay_official)。入群二维码见[交流群](/zh/community)。
