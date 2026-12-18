# TGMC — Telegram inside Minecraft

![Minecraft](https://img.shields.io/badge/Minecraft-26.2-brightgreen)
![Loader](https://img.shields.io/badge/Loader-Fabric-blue)
![Status](https://img.shields.io/badge/Status-Early%20Alpha-orange)

**No more annoying Alt+Tab.** Open Telegram Web directly inside Minecraft using an embedded Chromium browser powered by [Graphene](https://modrinth.com/project/grapheneui).

## What works right now (v0.1.2 Alpha)
- Client-side Fabric mod for Minecraft 26.2.
- Default keybind: `G` (configurable in *Options → Controls → Key Binds*).
- Opens Telegram Web in an embedded Chromium view; press `G` again to close.
- Single-player pause support (servers keep running in the background).
- Diagnostics script (`collect-diagnostics.bat`) for tracking down JCEF/Graphene performance issues.

## Planned features
- Customizable transparent UI.
- Minecraft gameplay recording.
- Game audio and microphone capture.
- Telegram video notes support.
- Performance optimizations.

## Requirements
- **Minecraft** 26.2
- **Fabric Loader** for 26.2
- **Fabric API** `0.161.0+26.2`
- **Graphene** `2.4.0` (separate library mod)
- **JDK 25** (only if building from source)

## Download
Grab the latest alpha build and source archive from the **[Releases](https://github.com/zoiske/tgmc/releases)** page.

Put `minecraft-telegram-0.1.2.jar` into your `.minecraft/mods` folder along with Fabric API and Graphene.

## Development
TGMC is developed by **zoiske** with coding, architecture, debugging, and documentation assistance from OpenAI ChatGPT.

> **Note:** Early development — features like camera/mic forwarding, video notes, and UI customization are not implemented yet. Telegram Web may ask you to log in; enter codes only in the official `web.telegram.org` interface.

---
*Unofficial project. Not affiliated with Telegram or Mojang Studios.*
