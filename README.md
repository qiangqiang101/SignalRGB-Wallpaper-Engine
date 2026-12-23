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

[中文 README](README.CN.md)

The first SignalRGB Wallpaper Engine Wallpaper coded with ~~Visual Basic~~ Csharp & Javascript.
<img width="1920" height="1029" alt="image" src="https://github.com/user-attachments/assets/745d50f9-de6d-439f-8237-cb1a6435daad" />

https://github.com/user-attachments/assets/5fba7161-b260-4840-be5c-b965bf197007

## 🛠️ Install
### Plugin
[![Click here to add this repo to SignalRGB](https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/blob/main/addtosrgbgithub.png?raw=true)](https://go.signalrgb.com/app/addon/install?url=https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine) | 
[![Click here to add this repo to SignalRGB](https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/blob/main/addtosrgbgitlab.png?raw=true)](https://go.signalrgb.com/app/addon/install?url=https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine)

### Wallpaper Client
Download **RGB Wallpaper** (`RGB-Wallpaper-Setup-x.y.z.exe`) from [GitHub](https://github.com/qiangqiang101/RGB-Wallpaper/releases) or [GitLab](https://gitlab.com/nollie/RGB-Wallpaper/-/releases). One installer sets it up for Lively Wallpaper and/or Wallpaper Engine, for all your displays. See the [RGB Wallpaper README](https://github.com/qiangqiang101/RGB-Wallpaper) for details.

## 🖥️ Setup & Multiple Displays
1. Install the plugin above and RGB Wallpaper, then apply **RGB Wallpaper** to each display in Lively Wallpaper or Wallpaper Engine.
2. Each display shows its port in the middle of the screen until it receives lighting: the primary display uses **8133**, the others **8134**, **8135**, … from left to right.
3. The plugin creates a wallpaper device on port **8133** (your primary display) automatically. For every other display, open the plugin's page in SignalRGB and use **Add Wallpaper Device**: enter a name and that display's port, then click **Add Device**.
4. Place the wallpaper devices in your SignalRGB layout. The port label disappears as soon as lighting arrives.

> **Tip:** to show the LEDs without a cover image, enter `none` in the **Cover Image** field.

## 🔧 Troubleshooting
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/wiki/Wallpapers">Troubleshooting Wiki (GitHub)</a>
- <a href="https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine/-/wikis/Troubleshooting">Troubleshooting Wiki (GitLab)</a>
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/discussions/categories/tech-support">Ask the community</a>

## 🖼️ Wallpaper Covers
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/wiki/Wallpapers">Official Wallpaper Covers (GitHub)</a>
- <a href="https://gitlab.com/nollie/SignalRGB-Wallpaper-Engine/-/wikis/Wallpapers">Official Wallpaper Covers (GitLab)</a>
- <a href="https://github.com/qiangqiang101/SignalRGB-Wallpaper-Engine/discussions/categories/community-wallpapers">Community Wallpaper Covers</a>

## 🚧 Prerequisite
- [SignalRGB](https://signalrgb.com/)
- [Lively Wallpaper](https://github.com/rocksdanister/lively/releases/latest) (recommended) or [Wallpaper Engine](https://store.steampowered.com/app/431960/Wallpaper_Engine/). Current Wallpaper Engine versions no longer run Application wallpapers; only its `windows_7_support` branch does ([how to switch](https://github.com/qiangqiang101/RGB-Wallpaper/blob/main/WPE.md)).
- [Wallpaper Client (GitHub)](https://github.com/qiangqiang101/RGB-Wallpaper/releases) or [Wallpaper Client (GitLab)](https://gitlab.com/nollie/RGB-Wallpaper/-/releases). No .NET runtime is needed.

## 🚀 Related Projects
- [RGB Wallpaper](https://github.com/qiangqiang101/RGB-Wallpaper): the wallpaper client
- [OpenRGB Wallpaper Engine Plugin](https://github.com/qiangqiang101/OpenRGB-Wallpaper-Engine)
