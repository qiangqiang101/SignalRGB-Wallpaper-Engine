# SignalRGB Wallpaper Engine 2
![Github All Releases](https://img.shields.io/github/downloads/qiangqiang101/SignalRGB-Wallpaper-Engine/total.svg)
![GitHub release (latest by date)](https://img.shields.io/github/v/release/qiangqiang101/SignalRGB-Wallpaper-Engine)
![GitHub](https://img.shields.io/github/license/qiangqiang101/SignalRGB-Wallpaper-Engine)
![GitHub branch checks state](https://img.shields.io/github/checks-status/qiangqiang101/SignalRGB-Wallpaper-Engine/main)
![GitHub issues](https://img.shields.io/github/issues/qiangqiang101/SignalRGB-Wallpaper-Engine)
![GitHub forks](https://img.shields.io/github/forks/qiangqiang101/SignalRGB-Wallpaper-Engine?style=social)
![GitHub Repo stars](https://img.shields.io/github/stars/qiangqiang101/SignalRGB-Wallpaper-Engine?style=social)
![YouTube Channel Subscribers](https://img.shields.io/youtube/channel/subscribers/UCAZlasvEy1euunP1M7nwj5Q?style=social)
[![Donate via PayPal](https://img.shields.io/badge/Donate-Paypal-brightgreen)](https://paypal.me/imnotmental)
[![Follow on Patreon](https://img.shields.io/badge/Donate-Patreon-orange)](https://www.patreon.com/imnotmental)

[ENGLISH README](README.md)

首款使用 ~~Visual Basic~~ C# 和 JavaScript 编写的 SignalRGB Wallpaper Engine 壁纸插件。
<img width="1920" height="1029" alt="image" src="https://github.com/user-attachments/assets/745d50f9-de6d-439f-8237-cb1a6435daad" />

https://github.com/user-attachments/assets/5fba7161-b260-4840-be5c-b965bf197007

## 🛠️ 安装说明
### 插件
[![点击此处将此仓库添加到 SignalRGB](https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/blob/main/addtosrgbgithub.png?raw=true)](https://go.signalrgb.com/app/addon/install?url=https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine) | 
[![点击此处将此仓库添加到 SignalRGB](https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/blob/main/addtosrgbgitlab.png?raw=true)](https://go.signalrgb.com/app/addon/install?url=https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine)

### 壁纸客户端
从 [GitHub](https://github.com/qiangqiang101/RGB-Wallpaper/releases) 或 [GitLab](https://gitlab.com/nollie/RGB-Wallpaper/-/releases) 下载 **RGB Wallpaper**（`RGB-Wallpaper-Setup-x.y.z.exe`）。一个安装程序即可为 Lively Wallpaper 和/或 Wallpaper Engine 安装，适用于所有显示器。详见 [RGB Wallpaper README](https://github.com/qiangqiang101/RGB-Wallpaper/blob/main/README.CN.md)。

## 🖥️ 设置与多显示器
1. 安装上方的插件和 RGB Wallpaper，然后在 Lively Wallpaper 或 Wallpaper Engine 中将 **RGB Wallpaper** 应用到每个显示器。
2. 在收到灯光数据之前，每个显示器的屏幕中央会显示其端口：主显示器使用 **8133**，其他显示器从左到右依次为 **8134**、**8135**……
3. 插件会自动创建一个端口为 **8133**（主显示器）的壁纸设备。其他显示器请在 SignalRGB 中打开插件页面，使用 **Add Wallpaper Device**：输入名称和该显示器的端口，然后点击 **Add Device**。
4. 将壁纸设备放入 SignalRGB 布局中。收到灯光数据后端口提示会自动消失。

> **提示：** 如需不显示遮罩图片，请在 **Cover Image** 中填写 `none`。

## 🔧 故障排除
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/wiki/Wallpapers">故障排除 Wiki (GitHub)</a>
- <a href="https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine/-/wikis/Troubleshooting">故障排除 Wiki (GitLab)</a>
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/discussions/categories/tech-support">咨询社区</a>

## 🖼️ 壁纸封面
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/wiki/Wallpapers">官方壁纸封面 (GitHub)</a>
- <a href="https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine/-/wikis/Wallpapers">官方壁纸封面 (GitLab)</a>
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/discussions/categories/community-wallpapers">社区壁纸封面</a>

## 🚧 前置需求
- [SignalRGB](https://signalrgb.com/)
- [Lively Wallpaper](https://github.com/rocksdanister/lively/releases/latest)（推荐）或 [Wallpaper Engine](https://store.steampowered.com/app/431960/Wallpaper_Engine/)。新版 Wallpaper Engine 已不再支持应用程序壁纸，仅 `windows_7_support` 分支仍可使用（[切换方法](https://github.com/qiangqiang101/RGB-Wallpaper/blob/main/WPE.CN.md)）。
- [壁纸客户端 (GitHub)](https://github.com/qiangqiang101/RGB-Wallpaper/releases) 或 [壁纸客户端 (GitLab)](https://gitlab.com/nollie/RGB-Wallpaper/-/releases)，无需安装 .NET 运行时。

## 🚀 相关项目
- [RGB Wallpaper](https://github.com/qiangqiang101/RGB-Wallpaper/blob/main/README.CN.md)：壁纸客户端
- [OpenRGB Wallpaper Engine 插件](https://github.com/qiangqiang101/OpenRGB-Wallpaper-Engine/blob/main/README.CN.md)
