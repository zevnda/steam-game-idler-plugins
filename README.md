<div align="center">
<img src="./.github/icon.png" width="80" alt="Steam Game Idler Plugins">

<h1>Steam Game Idler Plugins</h1>

Build plugins that add completely new features to **[Steam Game Idler](https://github.com/zevnda/steam-game-idler)** (SGI), and share them with everyone who uses it.

[![npm][npm]](https://www.npmjs.com/package/create-sgi-plugin)
[![License][license]](./LICENSE)
[![Discord][discord]](https://discord.com/invite/5kY2ZbVnZ8)

**[Build your own](#build-your-own)** · **[Install a plugin](#install-a-plugin)** · **[Plugins](#plugins)**
</div>

# Build Your Own

Get started with one command:

```bash
npm create sgi-plugin@latest
```

* Follow the **[quick start](https://steamgameidler.com/docs/plugins/quick-start)** to load your plugin in SGI and change it
* Read the **[plugin docs](https://steamgameidler.com/docs/plugins)** to see everything a plugin can do
* Learn from the code of the **[official plugins](./official)** and **[starter projects](./starters)**
* Let an **[AI agent](https://steamgameidler.com/docs/plugins/ai-agents)** build it for you, even if you can't code
* **[Submit your plugin](https://steamgameidler.com/docs/plugins/submitting)** so everyone can install it from inside SGI

# Install a Plugin

You install plugins from inside SGI, so you don't need to download anything from here

1. Click **Plugins** in the sidebar
2. Click **View** on a plugin to see its details
3. Click **Install** and review its permissions
4. Click **Allow and install** if you're happy with them

Plugins need **[Steam Sign-in](https://steamgameidler.com/docs/get-started/how-to-sign-in#steam-sign-in)**, and the **[plugins guide](https://steamgameidler.com/docs/features/plugins)** covers how to update and remove them

# Plugins

<!-- plugins:start - written by scripts/readme.mjs, so changes here get replaced -->

Plugins with<img src="./.github/official.svg" alt="Official" title="Official" width="22" align="absmiddle"> are made by SGI, and all others by the community

| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Plugin&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | What it does | Author |
|---|---|---|
| **[Built-in&nbsp;Docs&nbsp;&#40;Unofficial&#41;](https://github.com/Gezhibuge/sgi-docs/tree/88a59ffb472f86f91355c44151972807a8883869/plugin)** | Unofficial community plugin that puts the Steam Game Idler documentation inside the app: SGI features, plugin development guides and troubleshooting. Only Simplified Chinese is translated so far; other languages fall back to English. Translations may not be 100% accurate | [鸽纸不鸽](https://github.com/Gezhibuge) |
| **[Discord&nbsp;Remote<img src="./.github/official.svg" alt="Official" title="Official" width="22" align="absmiddle">](./official/discord-remote)** | Get notified in Discord about card drops, achievements, free games and more, and control SGI from your own server | [Steam&nbsp;Game&nbsp;Idler](https://github.com/zevnda/steam-game-idler) |
| **[Free&nbsp;Game&nbsp;Alerts<img src="./.github/official.svg" alt="Official" title="Official" width="22" align="absmiddle">](./official/free-game-alerts)** | See what Epic, GOG, itch.io and other stores are giving away, and get a notification for new games | [Steam&nbsp;Game&nbsp;Idler](https://github.com/zevnda/steam-game-idler) |
| **[Steam&nbsp;Chat<img src="./.github/official.svg" alt="Official" title="Official" width="22" align="absmiddle">](./official/steam-chat)** | Chat with Steam friends and groups, and reply automatically while you idle | [Steam&nbsp;Game&nbsp;Idler](https://github.com/zevnda/steam-game-idler) |
| **[Steam&nbsp;Discord&nbsp;Presence](https://github.com/itzExtinct7/sgi-discord-plugin/tree/c86bdfed0845843d2e9affc324b081fcb71606fe)** | Show your Steam Game Idler session on Discord with custom activity details, artwork and session timers | [Vinster&nbsp;Dourado](https://github.com/itzExtinct7) |
| **[Trade&nbsp;Manager<img src="./.github/official.svg" alt="Official" title="Official" width="22" align="absmiddle">](./official/trade-manager)** | Send and answer trade offers, spot bad ones, and swap spare trading cards | [Steam&nbsp;Game&nbsp;Idler](https://github.com/zevnda/steam-game-idler) |

<!-- plugins:end -->

# Contributing

* **[Translate a plugin](./TRANSLATING.md)** into your language
* **[Request a plugin](https://github.com/zevnda/steam-game-idler-plugins/issues/new?template=plugin_request.yml)** you would like to see
* **[Report a plugin](https://github.com/zevnda/steam-game-idler-plugins/issues/new/choose)** that does something it shouldn't
* **[Report security issues](./SECURITY.md)** privately

# Safety

* Every version of every plugin is reviewed before it can be installed
* Plugins never see your password or sign-in details, and can only do what you allow
* Every plugin's source code is public, and linked on its details page in SGI
* Community plugins are made by developers who aren't affiliated with SGI
* A review can miss something, so **you install plugins at your own risk**

# License
Copyright © 2026-2027 zevnda — **[MIT License](./LICENSE)**

[npm]: https://img.shields.io/npm/v/create-sgi-plugin?style=flat-square&color=%23d6409f&label=create-sgi-plugin
[license]: https://img.shields.io/badge/License-MIT-13a135?style=flat-square
[discord]: https://img.shields.io/discord/1445588897076871277?label=Discord&style=flat-square&color=%236577e6
