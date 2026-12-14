<!-- 本文件由 scripts/build_readme.py 生成，请勿直接修改。要改内容请编辑 data/tools.yaml 后重新生成。 -->

# Awesome Clean TV · 电视去广告大全

[![Stars](https://img.shields.io/github/stars/DU8866-nice/awesome-clean-tv?style=flat-square)](https://github.com/DU8866-nice/awesome-clean-tv) [![Last commit](https://img.shields.io/github/last-commit/DU8866-nice/awesome-clean-tv?style=flat-square)](https://github.com/DU8866-nice/awesome-clean-tv/commits) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

**简体中文** | [English](README.en.md)

> 让电视重新干净：Android TV、Google TV、国产电视、Fire TV、LG 和三星电视的去广告、换桌面和隐私工具精选。按品牌找方法，每个工具标明要不要电脑、要不要 root、能不能还原，星标每周自动刷新。

过去一个月，电视去广告成了 GitHub 上最热的话题之一：CleanYourTV 一个月拿到超过 5 万星，各品牌的方案一下冒出来一大批。方法大同小异：打开电视的 ADB 调试，用电脑、手机或 AI 助手停用广告和推荐组件，再换一个干净的桌面。

这份清单把能用的项目按电视品牌和使用方式整理好。先在下面的表里找到适合你的方法，动手前读一遍注意事项。

收录 71 个项目 · 数据更新于 2026-12-14

## 目录

- [按你的电视找方法](#pick)
- [动手前先看](#rules)
- [一站式清理：Android TV / Google TV](#cat-oneclick)（9）
- [国产电视专用](#cat-china)（7）
- [无广告桌面（Launcher）](#cat-launchers)（7）
- [Amazon Fire TV](#cat-firetv)（1）
- [LG webOS](#cat-webos)（14）
- [三星 Tizen](#cat-tizen)（7）
- [YouTube 去广告与 Roku](#cat-youtube)（3）
- [全屋网络层拦截](#cat-network)（7）
- [顺手把手机也清理了](#cat-phone)（7）
- [遥控、装应用和实用工具](#cat-tools)（6）
- [孩子看电视：答对题才能继续](#cat-kids)（3）
- [常见问题](#faq)
- [让 AI 助手帮你挑](#finder)
- [相关合集](#related)
- [参与贡献](#contributing)

<a id="pick"></a>
## 按你的电视找方法

| 你的电视 | 只有手机 | 有电脑 | 愿意 root |
|---|---|---|---|
| 小米、TCL、海信、创维等国产 Android 电视 | [GenTV](https://github.com/Elaine-Lynn/GenTV) | [aerial-tv](https://github.com/pengchujin/aerial-tv) 换桌面、[tv-fresh](https://github.com/wangrongding/tv-fresh)（小米，可交给 AI）、[CleanYourTV](https://github.com/Gathin23/cleanyourtv) | 不需要 |
| Google TV 和海外 Android TV（索尼、TCL、Chromecast 等） | [CleanYourTV 手机版](https://github.com/udhaykumarbala/cleanyourtv-app)、[Tellyscope](https://github.com/man15h/tellyscope)、[GenTV](https://github.com/Elaine-Lynn/GenTV) | [CleanYourTV](https://github.com/Gathin23/cleanyourtv)、[TV Detox](https://github.com/Ansub/tv-detox)、[Free My TV](https://github.com/simbasjungles/free-my-tv)、[CleanMyTV](https://github.com/wingedpanther/cleanmytv) | 不需要 |
| Amazon Fire TV | — | [dumbtv](https://github.com/humblemuzzu/dumbtv) | 不需要 |
| LG（webOS） | — | 用开发者模式换桌面：[Clean Your TV for LG](https://github.com/Razdva122/clean-your-tv-lg-webos)、[Free My TV](https://github.com/simbasjungles/free-my-tv) | 先 root（如 [faultmanager-autoroot](https://github.com/throwaway96/faultmanager-autoroot)），再用 [Glasshouse](https://github.com/rorygallagher2024/glasshouse)、[own-your-glass](https://github.com/JulioFerrero/own-your-glass) |
| 三星（Tizen） | — | [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung)、[Vetro](https://github.com/andrearicci93/vetro)、[Free My TV](https://github.com/simbasjungles/free-my-tv)、[TizenTube](https://github.com/reisxd/TizenTube) | [samsung-tv-root](https://github.com/chris-ritsen/samsung-tv-root)（仅两款机型） |
| Roku | — | [Playlet](https://github.com/iBicha/playlet)（YouTube 客户端） | — |
| 任何电视 | — | 在家里装 [Pi-hole](https://github.com/pi-hole/pi-hole) 或 [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome)，再加上电视专用拦截列表 | — |

<a id="rules"></a>
## 动手前先看

> [!WARNING]
> - **停用，不要删除。** 这里的工具大多用 `pm disable-user` 或 `pm uninstall --user 0` 处理系统应用，不动系统分区，都能还原（例如 `cmd package install-existing 包名`）。先备份应用列表，记好恢复方法。
> - **少数电视会出问题。** TV Detox 的作者提醒，有电视停用系统应用后卡在开机画面或反复重启。一次少停几个，每一步确认电视还正常。
> - **系统更新后可能复原。** tv-fresh 提到小米电视 OTA 更新后广告组件会恢复，更新后要重跑一次。
> - **root 有代价。** 可能失去保修；厂商会修补漏洞，新固件上多半用不了。
> - **只从官方渠道下载 APK。** SmartTube 的作者公告过开发环境中毒、部分构建可能受影响。最近 GitHub 上还冒出一批同名、同简介、同一天创建、星标数几乎一样的 IPTV 播放器仓库，明显是刷出来的。来路不明的 APK 不要装。

本清单不收录直播源、“免费看会员”的影视 APK 合集和第三方影视、短剧客户端。

**图例**：💻 需要电脑 · 📱 只用手机 · 🤖 可交给 AI 助手（Claude Code、Codex 等）· 🔓 需要 root · ↩️ 可还原 · 🆕 近 60 天新建 · 💤 超过一年未更新 · 📦 已归档

> [!NOTE]
> 标记依据各项目 README 的说明，只在 README 写明时才标，没标不代表不行。收录指核对过仓库说明，不等于在每台电视上实测过。

<a id="cat-oneclick"></a>
## 一站式清理：Android TV / Google TV

通过局域网 ADB 停用预装应用、广告和遥测服务，再换一个干净桌面。都不需要 root。

- **[cleanyourtv](https://github.com/Gathin23/cleanyourtv)** · ★ 64.8k · 💻 🤖 ↩️ 🆕<br>这一波电视清理的源头：备份、停用广告和遥测、装原生简洁桌面、恢复，一整套脚本和提示词，可以交给 Claude Code、Codex 执行；附机型清单，非 Android 电视也有手动关闭跟踪的指南。<br><sub>更新于 2026-12</sub>
- **[free-my-tv](https://github.com/simbasjungles/free-my-tv)** · ★ 7.2k · 💻 ↩️ 🆕<br>无广告的快速桌面，同时支持 Google TV、LG webOS 和三星 Tizen；不 root、不卸载任何东西，一个按钮就能换回原厂桌面。<br><sub>更新于 2026-12 · MIT</sub>
- **[cleanyourtv-app](https://github.com/udhaykumarbala/cleanyourtv-app)** · ★ 2.8k · 📱 ↩️ 🆕<br>CleanYourTV 的社区手机版：手机在 Wi-Fi 里找到电视，先给出清理计划，确认后先建还原点再清理，不需要电脑和 AI。<br><sub>更新于 2026-11 · MIT</sub>
- **[tellyscope](https://github.com/man15h/tellyscope)** · ★ 2.8k · 📱 🆕<br>用手机给 Android TV 清理预装、装应用、浏览和传文件，不用 root 也不用电脑。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[tv-detox](https://github.com/Ansub/tv-detox)** · ★ 2.5k · 💻 🤖 ↩️ 🆕<br>让旧 Android TV 重新变快：Claude Code 或 Codex 在电脑上操作，你只需在遥控器上按确定；应用只停用不删除，可随时撤销。<br><sub>更新于 2026-10 · MIT</sub><br><sub>💡 作者提醒：少数电视停用系统应用后卡在开机画面或反复重启，每一步都会先问你</sub>
- **[cleanmytv](https://github.com/wingedpanther/cleanmytv)** · ★ 985 · 💻 ↩️ 🆕<br>免费的 Mac / Windows 应用，通过 Wi-Fi 清理 Android TV 并装上无广告桌面，不用自己装 adb 或 Python；清理清单来自 CleanYourTV。<br><sub>更新于 2026-12 · MIT</sub>
- **[GenTV](https://github.com/Elaine-Lynn/GenTV)** · ★ 948 · 📱 ↩️ 🆕<br>无广告电视桌面加手机配套 App：用手机安装、清理预装、恢复改动，手机还能当遥控器和键盘；写明适配小米、TCL、海信、创维、索尼等品牌。<br><sub>更新于 2026-12 · MIT</sub>
- **[tv-home](https://github.com/mihirgupta0900/tv-home)** · ★ 917 · 💻 🤖 ↩️ 🆕<br>Wi-Fi 下清理变慢的 Android TV，换上苹果电视风格的小桌面；作者在 2GB 内存的 TCL Google TV 上停用 25 个应用，桌面内存占用从 192MB 降到 83MB。<br><sub>更新于 2026-10</sub>
- **[android-tv-debloat-toolkit](https://github.com/seun-novodev/android-tv-debloat-toolkit)** · ★ 852 · 💻<br>图形界面的 Android TV 工具箱：无线 ADB 连接、清理 TCL / Google TV 预装、装 APK。<br><sub>更新于 2026-10 · MIT</sub><br><sub>💡 作者说明已不积极维护</sub>

<a id="cat-china"></a>
## 国产电视专用

针对小米、TCL、海信、创维等国产电视的桌面和改造方案。国产电视打开 ADB 的方法各不相同，aerial-tv 的 README 里有一张按品牌整理的表。

- **[aerial-tv](https://github.com/pengchujin/aerial-tv)** · ★ 14.8k · 💻 ↩️ 🆕<br>给国产电视的一块干净桌面：仿 Apple TV，没有广告和推荐流，开机自动接管、待机不被清理，扫码用手机整理图标；适合小米、TCL、创维、索尼等。<br><sub>更新于 2026-12 · MIT</sub>
- **[tv-fresh](https://github.com/wangrongding/tv-fresh)** · ★ 833 · 💻 🤖 ↩️ 🆕<br>小米电视（国内版 MIUI TV）去广告、清理预装、换桌面的 Agent Skill 和一键脚本，所有操作都有还原命令，附固件分析记录。<br><sub>更新于 2026-10 · MIT</sub><br><sub>💡 系统 OTA 更新后广告组件可能恢复，需要重跑</sub>
- **[tvhome-zh](https://github.com/mclhm8182/tvhome-zh)** · ★ 361 · 🆕<br>苹果电视风格桌面的中文衍生版，把原本要改配置、重新编译的设置都做成遥控器上就能调，装完即用。<br><sub>更新于 2026-10</sub>
- **[quiet-tv](https://github.com/BeatsAD/quiet-tv)** · ★ 339 · 🆕<br>面向国内电视的轻量桌面：常用应用、信号源、壁纸、天气和应用管理，无广告、无推荐流，不用账号和 root；基于 CleanYourTV。<br><sub>更新于 2026-12 · MIT</sub>
- **[guizang-tv](https://github.com/op7418/guizang-tv)** · ★ 308 · 🆕<br>归藏电视：给国内小米电视做的简洁桌面，大字列表、壁纸轮播，一键进入游戏机和 Apple TV 的 HDMI 信号源。<br><sub>更新于 2026-10 · MIT</sub>
- **[MarcoTV](https://github.com/Pilipala9919/MarcoTV)** · ★ 303 · 🆕<br>免费开源的 Android 电视桌面：横向卡片、时钟屏保、风景壁纸，大量遥控器可调的设置。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[glasstv](https://github.com/jichun29/glasstv)** · ★ 104 · 🆕<br>GlassTV 玻璃桌面：无广告无推荐，壁纸、翻页时钟屏保和六宫格控制中心，另有 Android 4.4 精简版。<br><sub>更新于 2026-10</sub>

<a id="cat-launchers"></a>
## 无广告桌面（Launcher）

只想换桌面、不想动系统应用的话，装一个第三方桌面就够了。部分电视需要先用 ADB 把它设为默认桌面。

- **[AerialViews](https://github.com/theothernt/AerialViews)** · ★ 1.3k<br>Apple TV 航拍风格的屏保，支持 Android / Google TV、Fire TV 和 Nvidia Shield。<br><sub>更新于 2026-12</sub>
- **[tvOS-Launcher](https://github.com/techgenius1/tvOS-Launcher)** · ★ 725 · 🆕<br>纯 Java 写的轻量 tvOS 风格桌面，没有第三方运行时依赖，后台几乎不占 CPU。<br><sub>更新于 2026-12 · Apache-2.0</sub>
- **[Tigris](https://github.com/lesnolie/Tigris)** · ★ 716 · 🆕<br>把 Android TV 桌面换成 tvOS 风格：玻璃 Dock、Top Shelf 顶部内容、毛玻璃控制中心和相框屏保，另有兼容守护版。<br><sub>更新于 2026-12 · MIT</sub>
- **[omarchytv](https://github.com/piermark/omarchytv)** · ★ 638 · 🆕<br>Omarchy 风格的平铺桌面，支持 Android TV、LG webOS 和三星 Tizen，附 32 套主题和手机无线安装器。<br><sub>更新于 2026-12</sub>
- **[LtvLauncher](https://github.com/leanbitlab-org/LtvLauncher)** · ★ 525<br>从 FLauncher 分支出来的开源 Android TV 桌面，快速、注重隐私、可定制。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[tv-launcher](https://github.com/nielsvanvelzen/tv-launcher)** · ★ 501<br>为大屏设计的实验性桌面，可替换 Nvidia Shield、Chromecast with Google TV 等设备的默认桌面。<br><sub>更新于 2026-12 · GPL-3.0</sub><br><sub>💡 仍处于早期开发阶段</sub>
- **[Plume_Launcher](https://github.com/aradhyas8/Plume_Launcher)** · ★ 473 · 🆕<br>极简无广告桌面，只放你的应用和正在看的内容；没有账号和统计，安装包约 0.4MB。<br><sub>更新于 2026-12 · GPL-3.0</sub>

<a id="cat-firetv"></a>
## Amazon Fire TV

- **[dumbtv](https://github.com/humblemuzzu/dumbtv)** · ★ 2.4k · 💻 ↩️ 🆕<br>通过 ADB 去掉 Fire TV 的广告、跟踪和杂乱内容，保留你的应用和 HDMI 信号源，不 root，一条命令就能全部撤销。<br><sub>更新于 2026-12</sub>

<a id="cat-webos"></a>
## LG webOS

LG 电视比 Android 封闭：不 root 只能通过 LG 开发者模式装应用、换桌面；想彻底关掉广告和遥测要先 root，而 root 漏洞多数已被新固件修补。

- **[dev-manager-desktop](https://github.com/webosbrew/dev-manager-desktop)** · ★ 3.1k · 💻<br>管理开启了开发者模式或已 root 的 LG 电视的桌面工具：装应用、续期开发者模式等。<br><sub>更新于 2026-12 · Apache-2.0</sub>
- **[glasshouse](https://github.com/rorygallagher2024/glasshouse)** · ★ 2.7k · 🔓<br>已 root 的 LG 电视的控制台：隐私开关、去预装、广告和遥测拦截，可接 Home Assistant。<br><sub>更新于 2026-12 · MIT</sub>
- **[RootMyTV.github.io](https://github.com/RootMyTV/RootMyTV.github.io)** · ★ 2.6k · 🔓<br>最早的一键 root LG 电视方案，自动安装 Homebrew Channel。<br><sub>更新于 2026-11 · MIT</sub><br><sub>💡 README 自己说多半已经不能用在你的电视上</sub>
- **[webos-homebrew-channel](https://github.com/webosbrew/webos-homebrew-channel)** · ★ 1.9k<br>非官方的 webOS 应用商店和 root 相关工具，大多数 LG 改造项目都依赖它。<br><sub>更新于 2026-11 · MIT</sub>
- **[dejavuln-autoroot](https://github.com/throwaway96/dejavuln-autoroot)** · ★ 913 · 🔓<br>利用 DejaVuln 漏洞 root LG 电视并安装 Homebrew Channel，适用 webOS 3.5 及以上。<br><sub>更新于 2026-03 · AGPL-3.0</sub><br><sub>💡 2024 年机型和多数 webOS 5+ 新固件已修补</sub>
- **[cleanyourtv-WebOS](https://github.com/lasharor/cleanyourtv-WebOS)** · ★ 617 · 🔓 ↩️ 🆕<br>已 root 的 LG 电视的快速桌面，可选去掉 LG 的广告和遥测；不改系统文件，重启后能回到 LG 原桌面。<br><sub>更新于 2026-12</sub>
- **[faultmanager-autoroot](https://github.com/throwaway96/faultmanager-autoroot)** · ★ 542 · 🔓<br>利用 faultmanager 漏洞 root LG 电视并自动安装 Homebrew Channel，适用 webOS 4.0 到 10.0。<br><sub>更新于 2026-03 · AGPL-3.0</sub><br><sub>💡 能否成功取决于固件版本</sub>
- **[clean-your-tv-lg-webos](https://github.com/Razdva122/clean-your-tv-lg-webos)** · ★ 527 · 💻 🆕<br>LG 电视的个人桌面：应用自己排、可配置 Dock，没有推广行；装好后电脑可以关掉。<br><sub>更新于 2026-12</sub><br><sub>💡 不 root，只替换桌面，不会去掉 LG 其他界面里的广告</sub>
- **[lg-luma](https://github.com/ecklf/lg-luma)** · ★ 509 · 🔓 🆕<br>已 root 的 LG 电视的原生桌面，Apple TV 风格，带天气和收藏 Dock。<br><sub>更新于 2026-12 · MIT</sub>
- **[own-your-glass](https://github.com/JulioFerrero/own-your-glass)** · ★ 484 · 🔓<br>加固已 root 的 LG 电视：关掉麦克风和截屏上报，拦截广告和遥测地址，停用用不到的服务。<br><sub>更新于 2026-12 · MIT</sub>
- **[Hearth](https://github.com/rudra-avatar/Hearth)** · ★ 436 · 🆕<br>安静的 webOS 桌面：时钟、日期、天气和一排应用与信号源，支持 webOS 3 到最新版本。<br><sub>更新于 2026-12 · MIT</sub>
- **[webos-vibehack](https://github.com/OmkarK97/webos-vibehack)** · ★ 392 · 🆕<br>把苹果电视风格桌面移植到 LG webOS，通过 LG 开发者模式安装，README 写明了和 Android 版的区别。<br><sub>更新于 2026-10</sub>
- **[FreeMyTvWebOS](https://github.com/danielthejoker18/FreeMyTvWebOS)** · ★ 350 · 🆕<br>Free My TV 的 LG 版：60fps 无广告桌面，毛玻璃应用架、实时天气，不需要 root。<br><sub>更新于 2026-11 · MIT</sub>
- **[youtube-webos-cobalt-adfree](https://github.com/RF1705/youtube-webos-cobalt-adfree)** · ★ 328<br>LG 电视上带广告拦截和 SponsorBlock 的非官方 YouTube 客户端。<br><sub>更新于 2026-12</sub>

<a id="cat-tizen"></a>
## 三星 Tizen

三星电视通过开发者模式侧载应用，大多需要一台同网络的电脑。

- **[Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung)** · ★ 2.9k<br>给三星电视、投影仪和智能显示器侧载应用：自动找电视、生成签名证书并安装，附 130 多个应用的社区目录。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[TizenTube](https://github.com/reisxd/TizenTube)** · ★ 2.7k<br>三星电视上去掉 YouTube 广告并支持 SponsorBlock，现在也能独立安装。<br><sub>更新于 2026-10 · GPL-3.0</sub>
- **[TizenBrew](https://github.com/reisxd/TizenBrew)** · ★ 1.8k<br>在三星电视上一键安装 TizenTube 等改版应用，不用反复折腾 Tizen Studio。<br><sub>更新于 2026-05 · GPL-3.0</sub>
- **[samsung-tv-root](https://github.com/chris-ritsen/samsung-tv-root)** · ★ 656 · 🔓<br>作者为自己两台三星电视（QN90B、QN90F）写的 root 漏洞利用和改造记录。<br><sub>更新于 2026-11 · Unlicense</sub><br><sub>💡 只针对这两款机型</sub>
- **[vetro](https://github.com/andrearicci93/vetro)** · ★ 624<br>三星电视的一体化管理器：极简桌面、隐私开关和遥控器按键重映射，用电脑或手机浏览器操作。<br><sub>更新于 2026-12 · MIT</sub>
- **[quiet-tizen](https://github.com/jss8649/quiet-tizen)** · ★ 591 · ↩️ 🆕<br>让三星电视更安静、更适合当 HDMI 显示器的实操记录，附原生桌面和可撤销的清理工具。<br><sub>更新于 2026-10</sub><br><sub>💡 记录基于一台 2025 年 U8000F</sub>
- **[arn0-tv](https://github.com/NelsonEU/arn0-tv)** · ★ 297 · 🆕<br>三星电视的安静桌面：只有时钟、一排应用和一排游戏机信号源。<br><sub>更新于 2026-10</sub><br><sub>💡 作者只在自己的一台电视上用过</sub>

<a id="cat-youtube"></a>
## YouTube 去广告与 Roku

LG 和三星的方案分别见上面的 webOS 和 Tizen 分类。

- **[SmartTube](https://github.com/yuliskov/SmartTube)** · ★ 37.2k<br>Android TV 上最流行的第三方 YouTube 客户端，可跳过广告和赞助片段。<br><sub>更新于 2026-12 · MIT</sub><br><sub>💡 作者公告开发环境曾中毒、部分构建可能受影响，只从 F-Droid 或官方 Releases 下载最新版</sub>
- **[iSponsorBlockTV](https://github.com/dmunozv04/iSponsorBlockTV)** · ★ 7.4k<br>自托管服务，连接电视上的 YouTube 应用，自动跳过赞助和片头片段，适用于各种 YouTube for TV 客户端。<br><sub>更新于 2026-12 · GPL-3.0</sub><br><sub>💡 需要一台常开的电脑、NAS 或服务器运行</sub>
- **[playlet](https://github.com/iBicha/playlet)** · ★ 841<br>Roku 上注重隐私的非官方 YouTube 客户端。<br><sub>更新于 2026-12 · AGPL-3.0</sub>

<a id="cat-network"></a>
## 全屋网络层拦截

在家里放一台常开设备（树莓派、NAS 或路由器）做 DNS 拦截，电视、手机、盒子一起生效，不用改电视本身。可能误伤部分应用，遇到问题把对应域名加白名单。

- **[pi-hole](https://github.com/pi-hole/pi-hole)** · ★ 62.7k<br>最知名的家用 DNS 广告拦截器，整个局域网的设备一起生效。<br><sub>更新于 2026-12</sub>
- **[AdGuardHome](https://github.com/AdguardTeam/AdGuardHome)** · ★ 39.3k<br>全网广告和跟踪拦截 DNS 服务器，自带网页管理界面，部署简单。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[dns-blocklists](https://github.com/hagezi/dns-blocklists)** · ★ 29.7k<br>维护活跃、分级清晰的 DNS 拦截列表。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[anti-AD](https://github.com/privacy-protection-tools/anti-AD)** · ★ 11.0k<br>面向中文网络的广告过滤列表，支持 AdGuard Home、Pi-hole、dnsmasq 等。<br><sub>更新于 2026-12 · MIT</sub>
- **[AWAvenue-Ads-Rule](https://github.com/TG-Twilight/AWAvenue-Ads-Rule)** · ★ 7.0k<br>秋风广告规则：适配 AdGuard Home、AdAway、hosts、mosdns 等主流工具的中文广告规则。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[PiHoleBlocklist](https://github.com/Perflyst/PiHoleBlocklist)** · ★ 1.1k<br>冷门服务的拦截列表合集，包括 Fire TV、智能电视等专用列表。<br><sub>更新于 2026-09 · MIT</sub>
- **[lg-tv-blocklist](https://github.com/furkan-bayrak/lg-tv-blocklist)** · ★ 535<br>LG 电视专用的 DNS 拦截列表：遥测、广告和回传流量，每条有依据，分安全和严格两档。<br><sub>更新于 2026-12 · CC-BY-4.0</sub>

<a id="cat-phone"></a>
## 顺手把手机也清理了

同样的 ADB 方法也能清理安卓手机里的系统广告和预装。

- **[Shizuku](https://github.com/RikkaApps/Shizuku)** · ★ 36.6k · 📱 💤<br>让普通应用通过 ADB 权限调用系统接口，Canta 等免 root 工具都依赖它。<br><sub>更新于 2025-06 · Apache-2.0</sub>
- **[universal-android-debloater-next-generation](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation)** · ★ 10.8k · 💻<br>跨平台图形界面，通过 ADB 清理未 root 的安卓设备预装应用，附各品牌的建议清单。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[android-ad-cleaner](https://github.com/rddmwmddr/android-ad-cleaner)** · ★ 9.7k · 💻 🤖 ↩️ 🆕<br>关掉国产安卓手机系统里的广告、热搜、资讯推荐和营销推送；桌面客户端插上手机点几下即可，不 root、可还原，也支持 AI 助手执行。<br><sub>更新于 2026-12 · MIT</sub>
- **[Canta](https://github.com/samolego/Canta)** · ★ 8.5k · 📱<br>借助 Shizuku 在手机上直接卸载任意应用，不用 root 也不用电脑。<br><sub>更新于 2026-12 · LGPL-3.0</sub>
- **[Hail](https://github.com/aistra0528/Hail)** · ★ 7.8k · 📱<br>冻结、隐藏、挂起或卸载安卓应用，不需要 root。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[NOIR](https://github.com/Verlintas/NOIR)** · ★ 3.9k · 💻 ↩️ 🆕<br>在电脑上用 adb 审计安卓手机：扫出应用权限、上报地址和数据流向，给出可回滚的处置建议。<br><sub>更新于 2026-12 · MIT</sub>
- **[android-debloat-list](https://github.com/MuntashirAkon/android-debloat-list)** · ★ 511<br>安卓可清理应用的详细清单，附建议和已知风险。<br><sub>更新于 2025-12 · AGPL-3.0</sub>

<a id="cat-tools"></a>
## 遥控、装应用和实用工具

- **[tv-bro](https://github.com/truefedex/tv-bro)** · ★ 2.0k<br>为电视遥控器优化的浏览器，支持标签页、书签和语音搜索。<br><sub>更新于 2026-12 · BSD-3-Clause</sub>
- **[openshelf](https://github.com/wingedpanther/openshelf)** · ★ 1.4k · 🆕<br>Android TV 上的开源应用商店，从 GitHub Releases 安装开源电视应用，只用遥控器就行。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[HA-Firemote](https://github.com/PRProd/HA-Firemote)** · ★ 1.1k<br>Home Assistant 里的通用遥控器，支持 Fire TV、Android TV、Apple TV、Roku、小米盒子等。<br><sub>更新于 2026-12 · GPL-3.0</sub>
- **[skyadb](https://github.com/sky22333/skyadb)** · ★ 851 · 📱 🤖<br>装在安卓手机上的 ADB 助手：无线配对、装卸应用、传文件、截图、虚拟遥控器，可接入大模型操作设备。<br><sub>更新于 2026-11 · GPL-3.0</sub>
- **[matvt](https://github.com/virresh/matvt)** · ★ 400<br>用遥控器控制的 Android TV 虚拟鼠标，方便操作不适配遥控器的应用。<br><sub>更新于 2026-01 · GPL-3.0</sub><br><sub>💡 务必按 README 的安装后说明操作，否则可能需要恢复</sub>
- **[MacTV](https://github.com/pengchujin/MacTV)** · ★ 95<br>让电视更好用作 Mac 显示器：通过 HDMI-CEC 用 Mac 调电视音量、切信号源，也能用电视遥控器控制 Mac。<br><sub>更新于 2026-10 · MIT</sub>

<a id="cat-kids"></a>
## 孩子看电视：答对题才能继续

把屏幕时间和学习挂钩的电视应用，题目离线内置。

- **[StudyOnTV](https://github.com/chadyi/StudyOnTV)** · ★ 2.0k · 🆕<br>题了个题：先学再看，支持安卓电视、平板和手机，不需要自建服务器。<br><sub>更新于 2026-12</sub>
- **[PoHW](https://github.com/jagerzhang/PoHW)** · ★ 130 · 🆕<br>到点全屏弹出一道题，答对才能继续看，默认离线、不收集数据。<br><sub>更新于 2026-11</sub>
- **[GrowQuizLauncher](https://github.com/1zzzzzlll/GrowQuizLauncher)** · ★ 56 · 🆕<br>宝贝成长桌面：基于 Plume Launcher 的儿童桌面，定时出题，答对才回到动画片。<br><sub>更新于 2026-12 · GPL-3.0</sub>

<a id="faq"></a>
## 常见问题

**要花钱吗？**
这里收录的都是免费开源项目。

**会不会把电视弄坏？**
停用类操作都能还原，但确实有少数电视出过问题，见上面的注意事项。一次少改一点，保留恢复命令。

**电视怎么打开 ADB？**
Android TV 一般在“设置 → 关于”里连按版本号进入开发者模式，再打开 USB 调试或网络调试。国产电视各家方法不同，[aerial-tv 的 README](https://github.com/pengchujin/aerial-tv#安装) 里有小米、TCL、海尔、海信、OPPO 的打开方式。

**只换桌面能去掉所有广告吗？**
不能。换桌面只换掉首页，开机广告和弹窗推送多半来自系统应用，要配合停用相关组件，或者在路由器上做 DNS 拦截。

**星标数多久更新一次？**
每周一由 GitHub Actions 自动刷新并重新排序，链接每周检查一次。

<a id="finder"></a>
## 让 AI 助手帮你挑

这份清单也是一个 skill。把仓库里的 [`skills/clean-tv-finder`](skills/clean-tv-finder) 文件夹装进你的 AI 助手（或运行 `npx skills add DU8866-nice/awesome-clean-tv`），然后问它：

> 我家是小米电视，只有手机，想去掉开机广告，用哪个？

它会按你的电视品牌、手头的设备和能接受的风险，从清单里挑两三个并说明理由，同时提醒备份和还原方法。

<a id="related"></a>
## 相关合集

| 项目 | 说明 | ⭐ | 最近更新 |
|---|---|---:|---|
| [awesome-shizuku](https://github.com/timschneeb/awesome-shizuku) | 基于 Shizuku 的安卓应用合集。 | 11.2k | 2026-12 |
| [Awesome-Android-TV-FOSS-Apps](https://github.com/Generator/Awesome-Android-TV-FOSS-Apps) | Android TV 开源应用合集。 | 1.7k | 2026-12 |
| [awesome-webos](https://github.com/tolgakurtuluss/awesome-webos) | LG webOS 应用、桌面、root 工具和教程合集。 | 409 | 2026-12 |

<a id="contributing"></a>
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-clean-tv/issues/new/choose)，或者修改 [`data/tools.yaml`](data/tools.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。

## Star 趋势

[![Star History Chart](https://api.star-history.com/svg?repos=DU8866-nice/awesome-clean-tv&type=Date)](https://star-history.com/#DU8866-nice/awesome-clean-tv&Date)
