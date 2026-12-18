# Perlustro

[English](README.md) · 简体中文 · [Deutsch](README.de.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/menubar-dark.png">
  <img alt="顶栏中的 Perlustro：CPU 与 GPU 占用、风扇转速、内存、网速和电池" src="docs/media/menubar-light.png" width="600">
</picture>

Perlustro Pro 是一个 macOS 顶栏系统监视器，在菜单栏显示 CPU 和 GPU 占用、风扇转速、内存、网速和电量。
点击图标会弹出一张卡片，里面有近 10 分钟的曲线、电量的去向，以及占用最多的进程。

**[下载最新版本](https://github.com/CosmosRim/perlustro/releases/latest)** · 需要 macOS 14 或更高版本，Apple 芯片

## 卡片

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-zh-Hans-dark.png">
  <img alt="电池与能耗卡片：电源到系统的功率流向、历史曲线和电池信息" src="docs/media/card-zh-Hans-light.png" width="460">
</picture>

每个顶栏图标都会打开一张卡片。能量流显示从电源或电池进来多少瓦，又分给了芯片、屏幕、外接设备和其他部分。
电池卡片显示健康度、循环次数、电源适配器功率，以及一天内的电量变化。

## 简洁与详细

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/card-expand-zh-Hans-dark.gif">
  <img alt="点击能量流卡片，在简洁和详细之间切换" src="docs/media/card-expand-zh-Hans-light.gif" width="460">
</picture>

点击卡片或卡片底部的箭头，可以在简洁和详细之间切换。详细模式下，能量流会多出第三列，曲线带刻度，
下方还会列出占用最多的进程。卡片最下方的双箭头可以一次展开或收起全部卡片。

## 排列顶栏图标

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-arrange-zh-Hans-dark.gif">
  <img alt="把网络图标拖到 CPU 和内存旁边，两张卡片合并成一张" src="docs/media/guide-arrange-zh-Hans-light.gif" width="640">
</picture>

按住 ⌘ 拖动图标，可以把它放到顶栏的任意位置。紧挨在一起的图标会组成一组，点击时共用一张卡片；
中间留出空隙，它们的卡片就会分开显示。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/guide-reorder-zh-Hans-dark.gif">
  <img alt="把卡片从最下面拖到最上面" src="docs/media/guide-reorder-zh-Hans-light.gif" width="640">
</picture>

上下拖动卡片可以调整顺序，也可以在"布局"页里设置。

## 主窗口

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-energy-zh-Hans-dark.png">
  <img alt="主窗口的“能量与电池”页" src="docs/media/window-energy-zh-Hans-light.png" width="700">
</picture>

每项指标都有自己的页面，会随窗口大小伸缩，进程列表也更长。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/window-cpu-zh-Hans-dark.png">
  <img alt="CPU 页：频率、温度和负载，近 10 分钟的占用曲线，以及占用最多的应用" src="docs/media/window-cpu-zh-Hans-light.png" width="700">
</picture>

CPU、GPU、内存和网络页会列出占用最多的应用，每个应用下面可以展开它自己的进程，也可以直接在这里退出。
"布局"页用来选择顶栏显示哪些图标和卡片的顺序，"通用"页里有语言、外观、刷新间隔和更新。

## 安装

1. 从[最新版本](https://github.com/CosmosRim/perlustro/releases/latest)下载磁盘映像（.dmg）并打开，在弹出的窗口中把 Perlustro Pro 拖到"应用程序"文件夹上。
2. 第一次打开时，macOS 可能提示"无法验证开发者"。打开 系统设置 › 隐私与安全性，在页面下方点"仍要打开"，再确认一次。
   之后就能正常打开了。

Perlustro 每天检查一次新版本，点"安装并重新启动"即可更新。每个更新包都有签名，签名校验通过才会安装。

## 试用与激活

Pro 首次打开起可以免费试用 7 天。目前采用邀请制：在 通用 › 许可 › 激活… 中输入邀请码。
每个邀请码最多可激活 3 台 Mac，也可以解除某台 Mac 的激活，把名额留给别的设备。

## 语言

English、简体中文、繁體中文、日本語、한국어、Deutsch、Français、Español。

## 支持

support@perlustro.app
