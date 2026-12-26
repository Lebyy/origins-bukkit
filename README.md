<h1 align="center">Origins-Bukkit</h1>
<p align="center">
  <img src="assets/banner.svg" alt="Origins-Bukkit banner: Origins for Bukkit, maintained as a fork of Ruins6/Origins-Bukkit" width="100%">
</p>
<p align="center">
  <a href="https://github.com/Lebyy/origins-bukkit"><img alt="GitHub stars" src="https://img.shields.io/github/stars/Lebyy/origins-bukkit?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/origins-bukkit/network/members"><img alt="GitHub forks" src="https://img.shields.io/github/forks/Lebyy/origins-bukkit?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/origins-bukkit/issues"><img alt="GitHub issues" src="https://img.shields.io/github/issues/Lebyy/origins-bukkit?style=for-the-badge"></a>
  <a href="https://github.com/Lebyy/origins-bukkit/blob/master/LICENSE"><img alt="License: GPL 3.0" src="https://img.shields.io/github/license/Lebyy/origins-bukkit?style=for-the-badge"></a>
</p>

Origins for Bukkit and forks of Bukkit. This is **Lebyy's fork** of [Ruins6/Origins-Bukkit](https://github.com/Ruins6/Origins-Bukkit). The original plugin is by LemonyPancakes.

## 🧭 How it works

<p align="center">
  <img src="assets/flow.svg" alt="Flow: a joining player is checked by PlayerOriginChecker, chooses an origin in the picker GUI, is stored by StorageHandler, and is handled by origin listeners." width="100%">
</p>

A joining player is checked by `PlayerOriginChecker`. Once an origin is chosen in the picker GUI, `StorageHandler` saves the player record and the origin listeners apply the matching powers.

## 🎮 Origins included

Human, Enderian, Merling, Phantom, Elytrian, Blazeborn, Avian, Arachnid, Shulk, Feline, Potions, IronGolem, and Creeper.

## 🧰 Commands and requirements

The plugin registers the `/origins` command with `help`, `prune`, `reload`, `update`, and `give` subcommands.

It is built against Spigot `1.17.1` with `v1_17_R1` and `v1_18_R1` modules. Soft dependencies are ProtocolLib, PancakeLibCore, and PacketWrapper.

## 📦 Install

1. Download the plugin jar from the [Spigot resource page](https://www.spigotmc.org/resources/origins-bukkit-1-17-1-17-1.97926/).
2. Place the jar in your server's `plugins` folder.
3. Start the server.

## 🔗 Links

- [Upstream repository](https://github.com/Ruins6/Origins-Bukkit)
- [Issues](https://github.com/Lebyy/origins-bukkit/issues)
- [Maven](https://maven.apache.org/)

## 📝 License

[GPL 3.0](https://github.com/Lebyy/origins-bukkit/blob/master/LICENSE). Original project by LemonyPancakes, forked from [Ruins6/Origins-Bukkit](https://github.com/Ruins6/Origins-Bukkit).
