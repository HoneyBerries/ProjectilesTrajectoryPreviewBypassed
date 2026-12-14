<div align="center">
  <img src="icon.png" width="150">
  <h1>Projectile Trajectory Preview</h1>

  <a href="https://modrinth.com/mod/ptp"><img src="https://img.shields.io/badge/dynamic/json?color=158000&label=downloads&prefix=+%20&query=downloads&url=https://api.modrinth.com/v2/project/preyrsIh&logo=modrinth"></a>
  <a href="https://curseforge.com/minecraft/mc-mods/ptp"><img src="https://cf.way2muchnoise.eu/full_1348218_downloads.svg"></a>
</div>

> **This is a fork** of [Projectile Trajectory Preview](https://github.com/maDU59/ProjectilesTrajectoryPreview) by [maDU59_](https://github.com/maDU59). All the original work (the prediction engine, rendering, settings and API) is theirs. Please support the original project on [Modrinth](https://modrinth.com/mod/ptp) and [CurseForge](https://curseforge.com/minecraft/mc-mods/ptp).

Ever wondered where your arrow, snowball, or potion will land? This mod gives you a visual preview of projectile trajectories and highlights the target impact zone, so you can plan your shots with precision.

## 🔓 What this fork does

The upstream mod only works in singleplayer and LAN worlds, or on servers that also have the mod installed (a handshake is used to check this). This fork removes that restriction, so **the preview works everywhere, including on servers that don't have the mod**. It is your client and your game, and you should be free to decide what runs on it.

Concretely, compared to upstream:

- The server handshake is disabled (the code is still in the repository, commented out), so the preview is always available.
- The mod is built against **Minecraft 26.3** and requires Java 25 and Fabric API.
- A GitHub Actions workflow publishes a release for each `mod_version` pushed to `main`.

Everything else (supported projectiles, settings, API and Vivecraft compatibility) is unchanged from upstream.

> Server rules are your own responsibility. Some servers prohibit client-side mods that show extra information, so check the rules of a server before using this on it.

## 🔎 Features

- **Trajectory visualization:** see the path your projectile will follow before you launch it.
- **Target highlighting:** know where your shot is likely to land, with an outline and highlight on the targeted block or entity.
- **Many projectiles:** bow, crossbow (including multishot), trident, snowball, ender pearl, eggs, splash and lingering potions, experience bottles and fishing rod.
- **Customizable display:** change the color, opacity and style of the trajectory line, target outline and highlight, and toggle each projectile type individually.
- **Offhand support** and a keybind to toggle the preview.
- **Vivecraft compatibility** (optional).
- **Public API** (`ProjectileDataAPI`) so other mods can register their own projectiles.

## ⚙️ Configuration

To edit the settings of the mod:
- Use [Mod Menu](https://modrinth.com/mod/modmenu)
- Use the command `/ptpConfig setting value`
- Edit the config file in `.minecraft/config/ptp.json`

## ⚠️ Limitations and notes

- Minecraft projectiles often have a random offset, so the actual impact may sometimes differ a little from the preview.
- Modded items are not supported out of the box. Other mods can add support through the API, or you can open an issue and suggest one.

## 🛠️ Building

Requires Java 25.

```
./gradlew build      # jars end up in build/libs/
./gradlew runClient  # launch a dev client
```

## 📄 License

Released under the [MIT License](LICENSE), the same license as upstream. You are free to use, modify, redistribute and include it in modpacks.
