<!-- section:intro -->
TV debloating became one of the hottest topics on GitHub in the past month: CleanYourTV passed 50,000 stars in a month, and projects for every brand followed. The method is mostly the same: turn on ADB on the TV, use a computer, a phone or an AI agent to disable the ad and recommendation components, then switch to a clean home screen.

This list sorts the projects that work by TV brand and by what you need. Find your method in the table below, and read the warnings before you start.

<!-- section:pick -->
## Find the method for your TV

| Your TV | Phone only | With a computer | With root |
|---|---|---|---|
| Xiaomi, TCL, Hisense, Skyworth and other Chinese Android TVs | [GenTV](https://github.com/Elaine-Lynn/GenTV) | [aerial-tv](https://github.com/pengchujin/aerial-tv) for the launcher, [tv-fresh](https://github.com/wangrongding/tv-fresh) (Xiaomi, agent-friendly), [CleanYourTV](https://github.com/Gathin23/cleanyourtv) | Not needed |
| Google TV and other Android TVs (Sony, TCL, Chromecast and more) | [CleanYourTV app](https://github.com/udhaykumarbala/cleanyourtv-app), [Tellyscope](https://github.com/man15h/tellyscope), [GenTV](https://github.com/Elaine-Lynn/GenTV) | [CleanYourTV](https://github.com/Gathin23/cleanyourtv), [TV Detox](https://github.com/Ansub/tv-detox), [Free My TV](https://github.com/simbasjungles/free-my-tv), [CleanMyTV](https://github.com/wingedpanther/cleanmytv) | Not needed |
| Amazon Fire TV | — | [dumbtv](https://github.com/humblemuzzu/dumbtv) | Not needed |
| LG (webOS) | — | A new launcher through Developer Mode: [Clean Your TV for LG](https://github.com/Razdva122/clean-your-tv-lg-webos), [Free My TV](https://github.com/simbasjungles/free-my-tv) | Root first (for example [faultmanager-autoroot](https://github.com/throwaway96/faultmanager-autoroot)), then [Glasshouse](https://github.com/rorygallagher2024/glasshouse) or [own-your-glass](https://github.com/JulioFerrero/own-your-glass) |
| Samsung (Tizen) | — | [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung), [Vetro](https://github.com/andrearicci93/vetro), [Free My TV](https://github.com/simbasjungles/free-my-tv), [TizenTube](https://github.com/reisxd/TizenTube) | [samsung-tv-root](https://github.com/chris-ritsen/samsung-tv-root) (two models only) |
| Roku | — | [Playlet](https://github.com/iBicha/playlet) (YouTube client) | — |
| Any TV | — | Run [Pi-hole](https://github.com/pi-hole/pi-hole) or [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) at home and add a TV blocklist | — |

<!-- section:rules -->
## Before you start

> [!WARNING]
> - **Disable, don't delete.** Most tools here use `pm disable-user` or `pm uninstall --user 0` on system apps, which leaves the system partition alone and can be undone (for example with `cmd package install-existing <package>`). Back up the app list first and keep the restore steps.
> - **A few TVs have had problems.** The TV Detox author warns that some TVs got stuck at the logo or kept restarting after system apps were disabled. Change a few things at a time and check the TV after each step.
> - **Updates can undo it.** tv-fresh notes that OTA updates on Xiaomi TVs bring ad components back, so rerun it after updating.
> - **Root has a cost.** It can void the warranty, and vendors patch the exploits, so most stop working on new firmware.
> - **Only download APKs from official sources.** The SmartTube author announced their build machine was infected and some builds may be affected. GitHub has also recently seen a batch of IPTV player repositories with the same name and description, created on the same day with almost identical star counts, which is clearly fake. Don't install APKs of unknown origin.

This list does not include live TV playlists, APK bundles that unlock paid content, or third-party video and short-drama clients.

<!-- section:faq -->
## FAQ

**Does it cost anything?**
Everything listed here is free and open source.

**Can it break my TV?**
Disabling apps can be undone, but a few TVs have had problems; see the warnings above. Change a little at a time and keep the restore commands.

**How do I turn on ADB?**
On most Android TVs, open Settings → About, press the build number seven times to unlock Developer options, then turn on USB or network debugging. Chinese brands differ; [aerial-tv's README](https://github.com/pengchujin/aerial-tv#安装) has steps for Xiaomi, TCL, Haier, Hisense and OPPO (in Chinese).

**Does a new launcher remove every ad?**
No. It only replaces the home screen. Boot ads and pop-up promotions usually come from system apps, so disable those components too or block them with DNS on your router.

**How often are stars updated?**
Every Monday GitHub Actions refreshes the stars and re-sorts the list, and links are checked weekly.

<!-- section:finder -->
## Let your AI agent pick

This list is also a skill. Install the [`skills/clean-tv-finder`](skills/clean-tv-finder) folder in your AI agent (or run `npx skills add DU8866-nice/awesome-clean-tv`) and ask:

> I have a Sony Google TV and only a phone. How do I get rid of the sponsored rows?

It picks two or three entries for your brand, the devices you have and the risk you accept, explains why, and reminds you how to back up and undo.

<!-- section:contributing -->
## Contributing

Suggestions and corrections are welcome: [open an issue](https://github.com/DU8866-nice/awesome-clean-tv/issues/new/choose), or edit [`data/tools.yaml`](data/tools.yaml) and send a PR. See the [contributing guide](CONTRIBUTING.md). The README is generated by a script, so please don't edit it directly.
