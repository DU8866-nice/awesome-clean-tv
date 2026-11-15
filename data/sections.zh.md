<!-- section:intro -->
过去一个月，电视去广告成了 GitHub 上最热的话题之一：CleanYourTV 一个月拿到超过 5 万星，各品牌的方案一下冒出来一大批。方法大同小异：打开电视的 ADB 调试，用电脑、手机或 AI 助手停用广告和推荐组件，再换一个干净的桌面。

这份清单把能用的项目按电视品牌和使用方式整理好。先在下面的表里找到适合你的方法，动手前读一遍注意事项。

<!-- section:pick -->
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

<!-- section:rules -->
## 动手前先看

> [!WARNING]
> - **停用，不要删除。** 这里的工具大多用 `pm disable-user` 或 `pm uninstall --user 0` 处理系统应用，不动系统分区，都能还原（例如 `cmd package install-existing 包名`）。先备份应用列表，记好恢复方法。
> - **少数电视会出问题。** TV Detox 的作者提醒，有电视停用系统应用后卡在开机画面或反复重启。一次少停几个，每一步确认电视还正常。
> - **系统更新后可能复原。** tv-fresh 提到小米电视 OTA 更新后广告组件会恢复，更新后要重跑一次。
> - **root 有代价。** 可能失去保修；厂商会修补漏洞，新固件上多半用不了。
> - **只从官方渠道下载 APK。** SmartTube 的作者公告过开发环境中毒、部分构建可能受影响。最近 GitHub 上还冒出一批同名、同简介、同一天创建、星标数几乎一样的 IPTV 播放器仓库，明显是刷出来的。来路不明的 APK 不要装。

本清单不收录直播源、“免费看会员”的影视 APK 合集和第三方影视、短剧客户端。

<!-- section:faq -->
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

<!-- section:finder -->
## 让 AI 助手帮你挑

这份清单也是一个 skill。把仓库里的 [`skills/clean-tv-finder`](skills/clean-tv-finder) 文件夹装进你的 AI 助手（或运行 `npx skills add DU8866-nice/awesome-clean-tv`），然后问它：

> 我家是小米电视，只有手机，想去掉开机广告，用哪个？

它会按你的电视品牌、手头的设备和能接受的风险，从清单里挑两三个并说明理由，同时提醒备份和还原方法。

<!-- section:contributing -->
## 参与贡献

欢迎推荐项目或纠错：[提交 Issue](https://github.com/DU8866-nice/awesome-clean-tv/issues/new/choose)，或者修改 [`data/tools.yaml`](data/tools.yaml) 后提 PR，详见[贡献指南](CONTRIBUTING.md)。README 由脚本生成，请不要直接改它。
