# Catalog

Generated from data/tools.yaml. Fields: repo | stars | last push | needs (pc, phone, ai, root) | undo | description (zh / en)

## 一站式清理：Android TV / Google TV / One-stop cleanup for Android TV and Google TV

- https://github.com/Gathin23/cleanyourtv | stars=63619 | pushed=2026-12-06 | needs=pc,ai | undo=yes
  - 这一波电视清理的源头：备份、停用广告和遥测、装原生简洁桌面、恢复，一整套脚本和提示词，可以交给 Claude Code、Codex 执行；附机型清单，非 Android 电视也有手动关闭跟踪的指南。
  - Where this wave started: backup, disable ads and telemetry, install a native clean home screen and restore, as scripts and a prompt you can hand to Claude Code or Codex; includes a device list and a guide for non-Android TVs.
- https://github.com/simbasjungles/free-my-tv | stars=7000 | pushed=2026-12-07 | needs=pc | undo=yes
  - 无广告的快速桌面，同时支持 Google TV、LG webOS 和三星 Tizen；不 root、不卸载任何东西，一个按钮就能换回原厂桌面。
  - A fast, ad-free home screen for Google TV, LG webOS and Samsung Tizen; no root, nothing uninstalled, and one button brings back the factory home.
- https://github.com/udhaykumarbala/cleanyourtv-app | stars=2723 | pushed=2026-11-03 | needs=phone | undo=yes
  - CleanYourTV 的社区手机版：手机在 Wi-Fi 里找到电视，先给出清理计划，确认后先建还原点再清理，不需要电脑和 AI。
  - A community phone app for CleanYourTV: it finds the TV on Wi-Fi, shows the plan, makes a restore point and cleans up, with no laptop or AI needed.
- https://github.com/man15h/tellyscope | stars=2673 | pushed=2026-11-26 | needs=phone | undo=-
  - 用手机给 Android TV 清理预装、装应用、浏览和传文件，不用 root 也不用电脑。
  - Debloat an Android TV, install apps and browse or transfer files, all from your phone, without root or a PC.
- https://github.com/Ansub/tv-detox | stars=2474 | pushed=2026-10-30 | needs=pc,ai | undo=yes
  - 让旧 Android TV 重新变快：Claude Code 或 Codex 在电脑上操作，你只需在遥控器上按确定；应用只停用不删除，可随时撤销。
  - Makes an old Android TV fast again: Claude Code or Codex does the work from your laptop while you press OK on the remote; apps are turned off, never deleted.
  - caveat: The author warns a few TVs got stuck at the logo or kept restarting; it asks before every change
- https://github.com/wingedpanther/cleanmytv | stars=909 | pushed=2026-11-27 | needs=pc | undo=yes
  - 免费的 Mac / Windows 应用，通过 Wi-Fi 清理 Android TV 并装上无广告桌面，不用自己装 adb 或 Python；清理清单来自 CleanYourTV。
  - A free Mac and Windows app that cleans an Android TV over Wi-Fi and installs an ad-free home, with no adb or Python to set up; cleanup lists come from CleanYourTV.
- https://github.com/mihirgupta0900/tv-home | stars=895 | pushed=2026-10-18 | needs=pc,ai | undo=yes
  - Wi-Fi 下清理变慢的 Android TV，换上苹果电视风格的小桌面；作者在 2GB 内存的 TCL Google TV 上停用 25 个应用，桌面内存占用从 192MB 降到 83MB。
  - Debloats a slow Android TV over Wi-Fi and adds a small Apple TV-style home; on a 2 GB TCL Google TV it disabled 25 apps and cut home-screen memory from 192 MB to 83 MB.
- https://github.com/seun-novodev/android-tv-debloat-toolkit | stars=844 | pushed=2026-10-30 | needs=pc | undo=-
  - 图形界面的 Android TV 工具箱：无线 ADB 连接、清理 TCL / Google TV 预装、装 APK。
  - A GUI toolkit for Android TV: wireless ADB, debloating TCL and Google TV devices, and APK installs.
  - caveat: The author says it is not actively maintained
- https://github.com/Elaine-Lynn/GenTV | stars=731 | pushed=2026-12-07 | needs=phone | undo=yes
  - 无广告电视桌面加手机配套 App：用手机安装、清理预装、恢复改动，手机还能当遥控器和键盘；写明适配小米、TCL、海信、创维、索尼等品牌。
  - An ad-free TV launcher with a phone companion app that installs it, removes preinstalled apps, restores changes and doubles as a remote and keyboard; lists Xiaomi, TCL, Hisense, Skyworth, Sony and more.

## 国产电视专用 / For Chinese TV brands

- https://github.com/pengchujin/aerial-tv | stars=14208 | pushed=2026-12-06 | needs=pc | undo=yes
  - 给国产电视的一块干净桌面：仿 Apple TV，没有广告和推荐流，开机自动接管、待机不被清理，扫码用手机整理图标；适合小米、TCL、创维、索尼等。
  - A clean, Apple TV-style launcher for Chinese TVs with no ads or feeds; it takes over at boot, survives standby and can be arranged from your phone. Made for Xiaomi, TCL, Skyworth, Sony and others.
- https://github.com/wangrongding/tv-fresh | stars=828 | pushed=2026-10-25 | needs=pc,ai | undo=yes
  - 小米电视（国内版 MIUI TV）去广告、清理预装、换桌面的 Agent Skill 和一键脚本，所有操作都有还原命令，附固件分析记录。
  - An agent skill and scripts for China-market Xiaomi TVs (MIUI TV) that remove ads and preinstalled apps and swap the launcher, with an undo command for every step.
  - caveat: OTA updates can bring ad components back; rerun it afterwards
- https://github.com/mclhm8182/tvhome-zh | stars=354 | pushed=2026-10-27 | needs=- | undo=-
  - 苹果电视风格桌面的中文衍生版，把原本要改配置、重新编译的设置都做成遥控器上就能调，装完即用。
  - A Chinese fork of the Apple TV-style launcher that turns settings which needed config edits and rebuilds into remote-control options.
- https://github.com/BeatsAD/quiet-tv | stars=323 | pushed=2026-12-05 | needs=- | undo=-
  - 面向国内电视的轻量桌面：常用应用、信号源、壁纸、天气和应用管理，无广告、无推荐流，不用账号和 root；基于 CleanYourTV。
  - A light launcher for Chinese TVs with apps, inputs, wallpapers, weather and app management; no ads, no feed, no account or root; based on CleanYourTV.
- https://github.com/op7418/guizang-tv | stars=307 | pushed=2026-10-22 | needs=- | undo=-
  - 归藏电视：给国内小米电视做的简洁桌面，大字列表、壁纸轮播，一键进入游戏机和 Apple TV 的 HDMI 信号源。
  - GuiZang TV, a simple launcher for China-market Xiaomi TVs with large text, rotating wallpapers and one-click HDMI inputs for consoles and Apple TV.
- https://github.com/Pilipala9919/MarcoTV | stars=240 | pushed=2026-12-05 | needs=- | undo=-
  - 免费开源的 Android 电视桌面：横向卡片、时钟屏保、风景壁纸，大量遥控器可调的设置。
  - A free, open-source Android TV launcher with card rows, a clock screensaver, landscape wallpapers and many remote-friendly settings.
- https://github.com/jichun29/glasstv | stars=104 | pushed=2026-10-27 | needs=- | undo=-
  - GlassTV 玻璃桌面：无广告无推荐，壁纸、翻页时钟屏保和六宫格控制中心，另有 Android 4.4 精简版。
  - GlassTV, an ad-free launcher with wallpapers, a flip-clock screensaver and a control center, plus a lite build for Android 4.4.

## 无广告桌面（Launcher） / Ad-free launchers

- https://github.com/theothernt/AerialViews | stars=1239 | pushed=2026-12-06 | needs=- | undo=-
  - Apple TV 航拍风格的屏保，支持 Android / Google TV、Fire TV 和 Nvidia Shield。
  - An Apple TV aerial-style screensaver for Android and Google TV, Fire TV and Nvidia Shield.
- https://github.com/lesnolie/Tigris | stars=708 | pushed=2026-12-02 | needs=- | undo=-
  - 把 Android TV 桌面换成 tvOS 风格：玻璃 Dock、Top Shelf 顶部内容、毛玻璃控制中心和相框屏保，另有兼容守护版。
  - A tvOS-style Android TV home with a glass dock, Top Shelf content, a frosted control center and a photo screensaver, plus a compatibility Guard build.
- https://github.com/techgenius1/tvOS-Launcher | stars=670 | pushed=2026-11-30 | needs=- | undo=-
  - 纯 Java 写的轻量 tvOS 风格桌面，没有第三方运行时依赖，后台几乎不占 CPU。
  - A lightweight tvOS-style launcher in pure Java with no third-party runtime dependencies and almost no background CPU.
- https://github.com/piermark/omarchytv | stars=618 | pushed=2026-12-03 | needs=- | undo=-
  - Omarchy 风格的平铺桌面，支持 Android TV、LG webOS 和三星 Tizen，附 32 套主题和手机无线安装器。
  - An Omarchy-style tiling launcher for Android TV, LG webOS and Samsung Tizen, with 32 themes and a phone-based wireless installer.
- https://github.com/leanbitlab-org/LtvLauncher | stars=515 | pushed=2026-12-07 | needs=- | undo=-
  - 从 FLauncher 分支出来的开源 Android TV 桌面，快速、注重隐私、可定制。
  - A fast, private, customizable Android TV launcher forked from FLauncher.
- https://github.com/nielsvanvelzen/tv-launcher | stars=502 | pushed=2026-12-03 | needs=- | undo=-
  - 为大屏设计的实验性桌面，可替换 Nvidia Shield、Chromecast with Google TV 等设备的默认桌面。
  - An experimental big-screen launcher to replace the default home on devices like the Nvidia Shield or Chromecast with Google TV.
  - caveat: Still in early development
- https://github.com/aradhyas8/Plume_Launcher | stars=460 | pushed=2026-12-05 | needs=- | undo=-
  - 极简无广告桌面，只放你的应用和正在看的内容；没有账号和统计，安装包约 0.4MB。
  - A minimal, ad-free launcher with just your apps and what you were watching; no account or tracking, about 0.4 MB.

## Amazon Fire TV / Amazon Fire TV

- https://github.com/humblemuzzu/dumbtv | stars=2344 | pushed=2026-11-30 | needs=pc | undo=yes
  - 通过 ADB 去掉 Fire TV 的广告、跟踪和杂乱内容，保留你的应用和 HDMI 信号源，不 root，一条命令就能全部撤销。
  - Removes ads, tracking and clutter from a Fire TV over ADB while keeping your apps and HDMI inputs; no root, and one command undoes it all.

## LG webOS / LG webOS

- https://github.com/webosbrew/dev-manager-desktop | stars=3019 | pushed=2026-12-04 | needs=pc | undo=-
  - 管理开启了开发者模式或已 root 的 LG 电视的桌面工具：装应用、续期开发者模式等。
  - A desktop tool for LG TVs in Developer Mode or rooted: install apps, keep Dev Mode alive and more.
- https://github.com/RootMyTV/RootMyTV.github.io | stars=2553 | pushed=2026-11-20 | needs=root | undo=-
  - 最早的一键 root LG 电视方案，自动安装 Homebrew Channel。
  - The original one-click root for LG webOS TVs that installs Homebrew Channel.
  - caveat: Its README says it is unlikely to work on your TV
- https://github.com/rorygallagher2024/glasshouse | stars=2537 | pushed=2026-12-07 | needs=root | undo=-
  - 已 root 的 LG 电视的控制台：隐私开关、去预装、广告和遥测拦截，可接 Home Assistant。
  - A dashboard for rooted LG TVs with privacy controls, debloating, ad and telemetry blocking and a Home Assistant bridge.
- https://github.com/webosbrew/webos-homebrew-channel | stars=1865 | pushed=2026-11-24 | needs=- | undo=-
  - 非官方的 webOS 应用商店和 root 相关工具，大多数 LG 改造项目都依赖它。
  - The unofficial webOS homebrew store and root tooling that most LG projects build on.
- https://github.com/throwaway96/dejavuln-autoroot | stars=903 | pushed=2026-03-01 | needs=root | undo=-
  - 利用 DejaVuln 漏洞 root LG 电视并安装 Homebrew Channel，适用 webOS 3.5 及以上。
  - Roots LG TVs through DejaVuln and installs Homebrew Channel, for webOS 3.5 and newer.
  - caveat: Patched on 2024 models and recent firmware for most webOS 5+ TVs
- https://github.com/lasharor/cleanyourtv-WebOS | stars=602 | pushed=2026-12-06 | needs=root | undo=yes
  - 已 root 的 LG 电视的快速桌面，可选去掉 LG 的广告和遥测；不改系统文件，重启后能回到 LG 原桌面。
  - A fast home screen for rooted LG TVs with an optional debloat of LG ads and telemetry; system files are untouched and a reboot brings LG's home back.
- https://github.com/throwaway96/faultmanager-autoroot | stars=537 | pushed=2026-03-01 | needs=root | undo=-
  - 利用 faultmanager 漏洞 root LG 电视并自动安装 Homebrew Channel，适用 webOS 4.0 到 10.0。
  - Roots LG TVs through a faultmanager vulnerability and installs Homebrew Channel, for webOS 4.0 to 10.0.
  - caveat: Whether it works depends on your firmware
- https://github.com/Razdva122/clean-your-tv-lg-webos | stars=509 | pushed=2026-12-07 | needs=pc | undo=-
  - LG 电视的个人桌面：应用自己排、可配置 Dock，没有推广行；装好后电脑可以关掉。
  - A personal home screen for LG webOS with your apps, your order and a configurable dock, without sponsored rows; the computer can be switched off after setup.
  - caveat: No root; replaces the launcher only and does not remove ads elsewhere on LG screens
- https://github.com/ecklf/lg-luma | stars=488 | pushed=2026-12-02 | needs=root | undo=-
  - 已 root 的 LG 电视的原生桌面，Apple TV 风格，带天气和收藏 Dock。
  - A native Apple TV-style launcher for rooted LG TVs with weather and a favorites dock.
- https://github.com/JulioFerrero/own-your-glass | stars=470 | pushed=2026-11-30 | needs=root | undo=-
  - 加固已 root 的 LG 电视：关掉麦克风和截屏上报，拦截广告和遥测地址，停用用不到的服务。
  - Hardens a rooted LG TV: disables the microphones and screen-capture leak, blocks ad and telemetry endpoints and debloats unused services.
- https://github.com/rudra-avatar/Hearth | stars=404 | pushed=2026-12-06 | needs=- | undo=-
  - 安静的 webOS 桌面：时钟、日期、天气和一排应用与信号源，支持 webOS 3 到最新版本。
  - A calm webOS home with a clock, date, weather and one row of apps and inputs, from webOS 3 to the latest versions.
- https://github.com/OmkarK97/webos-vibehack | stars=392 | pushed=2026-10-19 | needs=- | undo=-
  - 把苹果电视风格桌面移植到 LG webOS，通过 LG 开发者模式安装，README 写明了和 Android 版的区别。
  - A webOS port of the Apple TV-style launcher, installed through LG Developer Mode, with notes on how it differs from Android.
- https://github.com/danielthejoker18/FreeMyTvWebOS | stars=351 | pushed=2026-11-25 | needs=- | undo=-
  - Free My TV 的 LG 版：60fps 无广告桌面，毛玻璃应用架、实时天气，不需要 root。
  - Free My TV for LG: an ad-free 60 fps home with a frosted app shelf and live weather, no root required.
- https://github.com/RF1705/youtube-webos-cobalt-adfree | stars=314 | pushed=2026-12-06 | needs=- | undo=-
  - LG 电视上带广告拦截和 SponsorBlock 的非官方 YouTube 客户端。
  - An unofficial YouTube client for LG webOS with ad blocking and SponsorBlock.

## 三星 Tizen / Samsung Tizen

- https://github.com/Apps2Samsung/Apps2Samsung | stars=2878 | pushed=2026-12-07 | needs=- | undo=-
  - 给三星电视、投影仪和智能显示器侧载应用：自动找电视、生成签名证书并安装，附 130 多个应用的社区目录。
  - Side-loads apps onto Samsung TVs, projectors and smart monitors: finds the TV, makes the signing certificate and installs, with a community catalog of 130+ apps.
- https://github.com/reisxd/TizenTube | stars=2645 | pushed=2026-10-16 | needs=- | undo=-
  - 三星电视上去掉 YouTube 广告并支持 SponsorBlock，现在也能独立安装。
  - Removes YouTube ads and adds SponsorBlock on Samsung TVs; now also works as a standalone app.
- https://github.com/reisxd/TizenBrew | stars=1782 | pushed=2026-05-18 | needs=- | undo=-
  - 在三星电视上一键安装 TizenTube 等改版应用，不用反复折腾 Tizen Studio。
  - Installs modded apps such as TizenTube on Samsung TVs in one click, without fighting Tizen Studio.
- https://github.com/chris-ritsen/samsung-tv-root | stars=636 | pushed=2026-11-14 | needs=root | undo=-
  - 作者为自己两台三星电视（QN90B、QN90F）写的 root 漏洞利用和改造记录。
  - Root exploits and mods the author built for their own two Samsung TVs, a QN90B and a QN90F.
  - caveat: Only for those two models
- https://github.com/jss8649/quiet-tizen | stars=584 | pushed=2026-10-20 | needs=- | undo=yes
  - 让三星电视更安静、更适合当 HDMI 显示器的实操记录，附原生桌面和可撤销的清理工具。
  - A hands-on guide to making a Samsung TV quieter and better as an HDMI display, with a native launcher and reversible cleanup tools.
  - caveat: Documented on one 2025 U8000F
- https://github.com/andrearicci93/vetro | stars=566 | pushed=2026-12-04 | needs=- | undo=-
  - 三星电视的一体化管理器：极简桌面、隐私开关和遥控器按键重映射，用电脑或手机浏览器操作。
  - An all-in-one Samsung TV manager with a minimal launcher, privacy switches and remote remapping, run from any browser on your network.
- https://github.com/NelsonEU/arn0-tv | stars=295 | pushed=2026-10-22 | needs=- | undo=-
  - 三星电视的安静桌面：只有时钟、一排应用和一排游戏机信号源。
  - A quiet Samsung TV home with just a clock, a row of apps and a row of consoles.
  - caveat: Built for and tested on the author's own TV

## YouTube 去广告与 Roku / YouTube without ads, and Roku

- https://github.com/yuliskov/SmartTube | stars=37003 | pushed=2026-12-05 | needs=- | undo=-
  - Android TV 上最流行的第三方 YouTube 客户端，可跳过广告和赞助片段。
  - The most popular third-party YouTube client for Android TV, with ad and sponsor skipping.
  - caveat: The author announced their build machine was infected and some builds may be affected; only download the latest from F-Droid or the official releases
- https://github.com/dmunozv04/iSponsorBlockTV | stars=7404 | pushed=2026-11-27 | needs=- | undo=-
  - 自托管服务，连接电视上的 YouTube 应用，自动跳过赞助和片头片段，适用于各种 YouTube for TV 客户端。
  - A self-hosted service that connects to the YouTube app on your TV and skips sponsors and intros automatically, for YouTube for TV clients.
  - caveat: Needs an always-on computer, NAS or server
- https://github.com/iBicha/playlet | stars=833 | pushed=2026-12-05 | needs=- | undo=-
  - Roku 上注重隐私的非官方 YouTube 客户端。
  - A privacy-focused unofficial YouTube client for Roku.

## 全屋网络层拦截 / Network-wide blocking

- https://github.com/pi-hole/pi-hole | stars=62552 | pushed=2026-12-03 | needs=- | undo=-
  - 最知名的家用 DNS 广告拦截器，整个局域网的设备一起生效。
  - The best-known home DNS ad blocker, covering every device on your network.
- https://github.com/AdguardTeam/AdGuardHome | stars=39121 | pushed=2026-12-05 | needs=- | undo=-
  - 全网广告和跟踪拦截 DNS 服务器，自带网页管理界面，部署简单。
  - A network-wide ad and tracker blocking DNS server with a built-in web UI.
- https://github.com/hagezi/dns-blocklists | stars=29514 | pushed=2026-12-07 | needs=- | undo=-
  - 维护活跃、分级清晰的 DNS 拦截列表。
  - Actively maintained, clearly tiered DNS blocklists.
- https://github.com/privacy-protection-tools/anti-AD | stars=11023 | pushed=2026-12-05 | needs=- | undo=-
  - 面向中文网络的广告过滤列表，支持 AdGuard Home、Pi-hole、dnsmasq 等。
  - An ad filter list aimed at Chinese-language sites, for AdGuard Home, Pi-hole, dnsmasq and more.
- https://github.com/TG-Twilight/AWAvenue-Ads-Rule | stars=6976 | pushed=2026-12-02 | needs=- | undo=-
  - 秋风广告规则：适配 AdGuard Home、AdAway、hosts、mosdns 等主流工具的中文广告规则。
  - AWAvenue ad rules for AdGuard Home, AdAway, hosts, mosdns and other popular blockers, focused on Chinese apps.
- https://github.com/Perflyst/PiHoleBlocklist | stars=1055 | pushed=2026-09-09 | needs=- | undo=-
  - 冷门服务的拦截列表合集，包括 Fire TV、智能电视等专用列表。
  - Blocklists for services other lists miss, including Fire TV and smart TV lists.
- https://github.com/furkan-bayrak/lg-tv-blocklist | stars=524 | pushed=2026-12-07 | needs=- | undo=-
  - LG 电视专用的 DNS 拦截列表：遥测、广告和回传流量，每条有依据，分安全和严格两档。
  - A DNS blocklist for LG webOS telemetry, ads and phone-home traffic, with evidence for each entry and safe and strict tiers.

## 顺手把手机也清理了 / Clean up your phone too

- https://github.com/RikkaApps/Shizuku | stars=35745 | pushed=2025-06-18 | needs=phone | undo=-
  - 让普通应用通过 ADB 权限调用系统接口，Canta 等免 root 工具都依赖它。
  - Lets normal apps use system APIs with ADB privileges; Canta and other no-root tools rely on it.
- https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation | stars=10589 | pushed=2026-12-07 | needs=pc | undo=-
  - 跨平台图形界面，通过 ADB 清理未 root 的安卓设备预装应用，附各品牌的建议清单。
  - A cross-platform GUI that debloats non-rooted Android devices over ADB, with recommendations per brand.
- https://github.com/rddmwmddr/android-ad-cleaner | stars=9451 | pushed=2026-12-01 | needs=pc,ai | undo=yes
  - 关掉国产安卓手机系统里的广告、热搜、资讯推荐和营销推送；桌面客户端插上手机点几下即可，不 root、可还原，也支持 AI 助手执行。
  - Turns off system ads, trending searches, news feeds and marketing pushes on Chinese Android phones; plug in and click in the desktop client, no root, reversible, and agent-friendly.
- https://github.com/samolego/Canta | stars=8153 | pushed=2026-12-03 | needs=phone | undo=-
  - 借助 Shizuku 在手机上直接卸载任意应用，不用 root 也不用电脑。
  - Uninstalls any app right on the phone with Shizuku, without root or a computer.
- https://github.com/aistra0528/Hail | stars=7653 | pushed=2026-11-26 | needs=phone | undo=-
  - 冻结、隐藏、挂起或卸载安卓应用，不需要 root。
  - Disable, hide, suspend or uninstall Android apps without root.
- https://github.com/Verlintas/NOIR | stars=3826 | pushed=2026-12-05 | needs=pc | undo=yes
  - 在电脑上用 adb 审计安卓手机：扫出应用权限、上报地址和数据流向，给出可回滚的处置建议。
  - A desktop audit of an Android phone over adb: permissions, reporting endpoints and data flows, with reversible fixes.
- https://github.com/MuntashirAkon/android-debloat-list | stars=508 | pushed=2025-12-28 | needs=- | undo=-
  - 安卓可清理应用的详细清单，附建议和已知风险。
  - A detailed list of Android apps you can debloat, with suggestions and known risks.

## 遥控、装应用和实用工具 / Remotes, app installs and utilities

- https://github.com/truefedex/tv-bro | stars=1985 | pushed=2026-12-01 | needs=- | undo=-
  - 为电视遥控器优化的浏览器，支持标签页、书签和语音搜索。
  - A web browser built for TV remotes, with tabs, bookmarks and voice search.
- https://github.com/wingedpanther/openshelf | stars=1284 | pushed=2026-11-29 | needs=- | undo=-
  - Android TV 上的开源应用商店，从 GitHub Releases 安装开源电视应用，只用遥控器就行。
  - An app store for Android TV that installs open-source TV apps from GitHub releases using only the remote.
- https://github.com/PRProd/HA-Firemote | stars=1121 | pushed=2026-12-07 | needs=- | undo=-
  - Home Assistant 里的通用遥控器，支持 Fire TV、Android TV、Apple TV、Roku、小米盒子等。
  - A Home Assistant remote for Fire TV, Android TV, Apple TV, Roku, Xiaomi boxes and more.
- https://github.com/sky22333/skyadb | stars=832 | pushed=2026-11-21 | needs=phone,ai | undo=-
  - 装在安卓手机上的 ADB 助手：无线配对、装卸应用、传文件、截图、虚拟遥控器，可接入大模型操作设备。
  - An ADB helper that runs on an Android phone: wireless pairing, app management, file transfer, screenshots and a virtual remote, with optional LLM control.
- https://github.com/virresh/matvt | stars=398 | pushed=2026-01-15 | needs=- | undo=-
  - 用遥控器控制的 Android TV 虚拟鼠标，方便操作不适配遥控器的应用。
  - A virtual mouse for Android TV driven by the remote, for apps that don't support it.
  - caveat: Follow the after-install steps in the README or you may need to recover the device
- https://github.com/pengchujin/MacTV | stars=94 | pushed=2026-10-01 | needs=- | undo=-
  - 让电视更好用作 Mac 显示器：通过 HDMI-CEC 用 Mac 调电视音量、切信号源，也能用电视遥控器控制 Mac。
  - Makes a TV a better Mac display: control the TV's volume and inputs from the Mac over HDMI-CEC, and the Mac from the TV remote.

## 孩子看电视：答对题才能继续 / Kids: answer a question to keep watching

- https://github.com/chadyi/StudyOnTV | stars=1932 | pushed=2026-12-07 | needs=- | undo=-
  - 题了个题：先学再看，支持安卓电视、平板和手机，不需要自建服务器。
  - Learn first, watch later, on Android TVs, tablets and phones, with no server to run.
- https://github.com/jagerzhang/PoHW | stars=127 | pushed=2026-11-23 | needs=- | undo=-
  - 到点全屏弹出一道题，答对才能继续看，默认离线、不收集数据。
  - Pops up a full-screen question on a schedule; answer it to keep watching. Offline by default, no data collected.
- https://github.com/1zzzzzlll/GrowQuizLauncher | stars=52 | pushed=2026-12-03 | needs=- | undo=-
  - 宝贝成长桌面：基于 Plume Launcher 的儿童桌面，定时出题，答对才回到动画片。
  - A kids' launcher based on Plume Launcher that asks a question on a timer before returning to cartoons.
