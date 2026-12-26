# Ryu Garage — Drift System

Turn a street car into a drift car with a kit, tune it, score your slides and put it back to stock whenever you want.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7871093)** · **[📺 Video](https://www.youtube.com/watch?v=Wp3VeRDeYHw)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)** · **[🌐 Website](https://ryugarage.com)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex and the CFX Portal.

---

<p align="center">
  <img src="images/cover.jpg" alt="Drift System" width="900">
</p>

## Video

<p align="center">
  <a href="https://www.youtube.com/watch?v=Wp3VeRDeYHw"><img src="images/video.jpg" alt="Watch the Drift System video" width="900"></a>
</p>

## What it does

The player fits a drift kit on a street car, step by step. Three kit levels change how the car slides, a tuning panel fine tunes the installed kit, and a handbrake kick starts the slide the way you expect. The original handling is saved before the install and comes back exactly when the kit is removed.

## Features

### Kits

- **3 kit levels**: three items with different behaviour
- **Guided installation**: the player fits the kit step by step, with the item or with `/drift`
- **Exact restore**: the original handling is saved before the install and comes back on removal

### Driving

- **Tuning panel**: fine tune the installed kit
- **Handbrake kick**: starts the slide the way you expect
- **Score**: points for your drifts

### Server

- Saved **per plate**, also with cloned plates
- **Server control**: allowed classes and models, permissions and owner check
- **10 languages**: EN, PT-BR, ES, FR, DE, IT, RU, ZH, JA, KO

<p align="center">
  <img src="images/screens.jpg" alt="Drift System screens" width="900">
</p>

In game, installing the kit, tuning it and the live score:

<p align="center">
  <img src="images/install.jpg" alt="Guided install" width="900">
</p>

<p align="center">
  <img src="images/tune.jpg" alt="Drift Tune panel" width="900">
</p>

<p align="center">
  <img src="images/score.jpg" alt="Live score" width="900">
</p>

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib)
- [`oxmysql`](https://github.com/overextended/oxmysql) (database mode)
- **OneSync** enabled on the server
- **GTA game build 1604 or newer** (`sv_enforceGameBuild`)
- Your framework, if any

## Frameworks

- vRP (Creative Network, Creative V5 and the other Creatives)
- VRPeX
- QBCore
- ESX
- Standalone

Step by step for every framework: **[INSTALL.md](INSTALL.md)**

## What is open

`config.lua`, the locales, the SQL file, every framework bridge and the whole UI ship
unencrypted and are yours to edit. Only the core logic is escrow protected.

## Support

Need help with the install? Open a ticket on our [Discord](https://discord.gg/WutjUKnpsa).
