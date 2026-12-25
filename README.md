<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header_dark.png">
    <img src="assets/header_light.png" alt="ForgeMiner Studio">
  </picture>
</p>

<p align="center"><b>The Windows app for <a href="https://github.com/0xHashRaptor/ForgeMiner">ForgeMiner</a>: pick a coin, a pool and a wallet and mine without batch files, watch every card live, overclock with or without mining, and see what each coin earns on your cards.</b></p>

<p align="center">
  <a href="https://github.com/0xHashRaptor/ForgeMinerStudio/releases"><img src="assets/badge_version.svg" alt="version 2.3.0"></a>
  <a href="#download"><img src="assets/badge_platform.svg" alt="platform: Windows 10 | 11"></a>
  <a href="#requirements"><img src="assets/badge_gpu.svg" alt="GPU: NVIDIA Pascal–RTX 50 + CMP | AMD RX 400–9000"></a>
</p>
<p align="center">
  <a href="https://forgeminer.org"><img src="assets/badge_site.svg" alt="site: forgeminer.org"></a>
  <a href="https://t.me/ForgeMiner"><img src="assets/badge_telegram.svg" alt="Telegram: Releases"></a>
  <a href="https://discord.gg/CyU6ASQWSy"><img src="assets/badge_discord.svg" alt="Discord: Community"></a>
</p>

<p align="center"><img src="assets/screens/en/home.png" width="860" alt="ForgeMiner Studio: Home"></p>

<p align="center"><b><a href="README_RU.md">Русская версия</a></b></p>

---

## Contents

- [Overview](#overview)
- [Download](#download)
- [Quick start](#quick-start)
- [What's inside](#whats-inside)
  - [Mining setup](#mining-setup)
  - [Monitor](#monitor)
  - [Overclock](#overclock)
  - [Income, calculator and exchanges](#income-calculator-and-exchanges)
  - [Coin tests and history](#coin-tests-and-history)
  - [Protection and game mode](#protection-and-game-mode)
  - [PC check and updates](#pc-check-and-updates)
- [Coins](#coins)
- [Requirements](#requirements)
- [Verify the download](#verify-the-download)
- [Your data](#your-data)
- [FAQ](#faq)
- [Dev fee](#dev-fee)
- [Community](#community)

---

## Overview

ForgeMiner Studio puts everything ForgeMiner can do into one window. You choose what to mine and where, Studio finds the fastest server of the pool, starts `forge.exe` and watches it: hashrate, shares, power, temperatures and fans of every card, with history and alarms. The Overclock page changes a card right now, with the miner running or without it, and the Income page shows what each coin brings on your own cards after the fees and the power bill.

- **Mining is done by `forge.exe`**, exactly as with a `.bat` file. Studio sets it up, starts it, stops it and puts the card settings back.
- **Opening Studio only reads the cards.** Mining starts and settings change only when you press **Start miner** or **Apply**.
- **The same version as ForgeMiner.** Studio 2.3.0 comes with ForgeMiner 2.3.0, and every new ForgeMiner release brings a Studio of the same number.
- English and Russian, light and dark theme. On the first start Studio speaks Russian on a Russian Windows and English everywhere else; the switch at the bottom of the menu changes it at any time.

## Download

[**Releases**](https://github.com/0xHashRaptor/ForgeMinerStudio/releases) → `ForgeMinerStudio-<version>-windows.zip`. Unpack it anywhere and run `ForgeMinerStudio.exe`.

**Version 2.3.0:** [ForgeMinerStudio-2.3.0-windows.zip](https://github.com/0xHashRaptor/ForgeMinerStudio/releases/download/v2.3.0/ForgeMinerStudio-2.3.0-windows.zip) · [SHA256SUMS](https://github.com/0xHashRaptor/ForgeMinerStudio/releases/download/v2.3.0/SHA256SUMS) · [what's new](https://github.com/0xHashRaptor/ForgeMinerStudio/releases/tag/v2.3.0)

The archive holds Studio, its guides and the miner it runs, taken byte for byte from the official [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) Windows release of the same version:

| In the archive | What it is |
|---|---|
| `ForgeMinerStudio.exe` | The app |
| `forge.exe`, `neb-datasets.bin` | ForgeMiner itself and its NEB datasets, as in its release: `forge.exe` has the same SHA-256 |
| `Studio - guide (English).txt` | The guide in English |
| `Studio - инструкция.txt`, `Studio - разгон.txt`, `Studio - калькулятор.txt` | Detailed guides in Russian |
| `Studio - notices.txt` | Licenses of the coin logos Studio shows |

The coin folders with ready `.bat` launchers are in the [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) download. Studio does not need them, and it saves any setup of yours as a `.bat` too.

## Quick start

1. Download `ForgeMinerStudio-<version>-windows.zip` from [Releases](https://github.com/0xHashRaptor/ForgeMinerStudio/releases) and unpack it.
2. Run `ForgeMinerStudio.exe`. For the overclock, run it as administrator (Studio offers **Open as administrator** where it is needed).
3. Open **Mining setup → Simple**, pick the coin and the pool and paste your wallet address or pool login. Studio checks the pool's servers and takes the fastest one.
4. Press **Start miner**. The first time, Studio shows the ForgeMiner it found: the `forge.exe` next to it is recognised as the official one (**Verified SHA-256**). Press **Start selected miner**.
5. Watch it in **Monitor**. The button in the top bar stops the miner, and the card settings go back to what they were.

## What's inside

One menu on the left for every page; the bar at the top shows what the miner is doing and holds the only **Start miner / Stop miner** button. Keys: **Ctrl+K** calculator, **Ctrl+M** exchanges, **Ctrl+L** overclock, **Ctrl+O** / **Ctrl+S** open and save a profile.

### Mining setup

<p align="center"><img src="assets/screens/en/setup.png" width="800" alt="Mining setup"></p>

- **Simple**: 18 coins, each pool with all its servers, regions and TCP / TLS ports, the fastest server picked by itself (or by hand), the wallet, and a card overclock that the miner applies at the start and takes back when it stops.
- **Detailed**: every ForgeMiner option on one screen: per-card overclock and fans, temperature limits, the auto-tuner, NEB with a second coin and its share of time, the watchdog for a card that hangs (`--watchdog`, also a reboot of the PC), a share of the GPU for a PC people use (`--gpu-usage`), a video memory limit (`--vram-limit`), the monitor rate while mining (`--display-hz`), the API and more.
- **Profiles**: save a setup as a `.forgeoc` file and start it from Home with one click, or export it as a `.bat` to run without Studio.

### Monitor

The hashrate of every card over 1 minute, 5 minutes or the whole session, power and hashrate per watt, accepted, late and rejected shares, a table of all cards, the miner's own log and what the pool reports. When the miner stops answering, Studio says so and shows when the last data came; the numbers on screen are from then.

### Overclock

<p align="center"><img src="assets/screens/en/tune.png" width="800" alt="Overclock: offsets, power limit and fans"></p>

- **Sliders** show every setting of a card at once: core and memory offsets, power limit and fans on NVIDIA; clock maximums, power limit and voltage offset on AMD (AMD fan speed is read only). **Apply** sends them to the driver right away, with the miner running or without it, and they stay there after Studio closes; **Restore** puts back what Studio changed with the sliders on this card in this session; a core lock is taken back by its own **Release** button. The button at the top right takes the sliders into a window of their own.
- **One setting at a time** changes a single value when you need just that.

<p align="center"><img src="assets/screens/en/locks.png" width="800" alt="Overclock: core lock, memory lock and core voltage"></p>

- **Locks & voltage**: core lock, memory lock with the 405 / 810 MHz presets and NVIDIA core voltage (a target or an offset); XBAR and MSVDD too. The memory clock, voltage, XBAR and MSVDD are held by ForgeMiner itself (`forge.exe` 2.3.0, included): they stay while the card idles, runs a game or mines with ForgeMiner. When another miner starts computing on the card, they come off within half a second and **GPU status** says so. To mine with them, put them into the miner launch (`--mclk`, `--vddoff` …).
- **GPU status** in the bottom bar lists everything Studio holds or could not put back; on exit Studio releases its holds and checks the answers.
- **Overclock with every start** and **Auto-tuner** lead to the launch settings, where the miner applies the overclock for the whole run and returns the card when it stops.

### Income, calculator and exchanges

<p align="center"><img src="assets/screens/en/markets.png" width="800" alt="Income: exchanges"></p>

- **By my tests**: the coins ranked by what they earn on your own cards, from your measurements with accepted shares, after the miner's and the pool's fees and the power bill.
- **Calculator**: hashrate, power, price per kWh (in ₽ or USDT), pool and miner fee; the yield and prices come from public sources with one click, the result for a day, 7 and 30 days. **Use session** takes the numbers from the miner that runs now.
- **Exchanges**: the public markets of each coin with the last price and the 24-hour volume in USD, sorted by volume; **Open** takes you to the pair in your browser.

### Coin tests and history

- **Coin tests** measure the chosen coins one after another on this PC (20 s warm-up and 60 s measurement by default), without touching the overclock already set. **Results** keeps the hashrate, power, efficiency and temperatures of every card; **Compare** sets two runs side by side; CSV export has one line per card.
- **History** draws hashrate, power, temperatures and net income over 24 hours, 7 or 30 days, for the whole PC or one card, and exports it as CSV.

### Protection and game mode

<p align="center"><img src="assets/screens/en/protection.png" width="800" alt="Protection"></p>

For each rule choose **Off**, **Warn** or **Stop miner**:

| Rule | Default |
|---|---|
| Temperature: core from 85 °C or memory from 106 °C, two readings in a row | Stop miner |
| Hashrate drop of 30 % for 90 s (not for NEB, whose network changes the model, or for two coins) | Warn |
| A card idle or lost for 60 s | Warn |
| No accepted share for 15 minutes | Warn |
| Pool connection lost without new work for 120 s (a restart can be turned on) | Warn |
| No fresh data from the miner for 60 s | Warn |
| Hot Spot from 100 °C | Warn |
| Fans under 300 RPM at a core from 70 °C | Warn |
| 5 % rejected shares (from 20 shares) | Warn |

**Game mode**: add the `.exe` of your games. When one starts, Studio stops its miner; 15 seconds after the last game closes, it starts the same setup again.

### PC check and updates

<p align="center"><img src="assets/screens/en/health.png" width="800" alt="PC check"></p>

- **Cards and drivers**: free RAM and disk, the driver, CUDA or OpenCL and the video memory of every card.
- **Which coins run**: an estimate for every coin on the chosen card by the rules of ForgeMiner 2.3.0 (architecture, driver, memory).
- **Overclock conflicts**: other GPU tools that are running and the offsets that are set now.
- **Report**: a text file for support, without profiles, passwords or wallets.
- **Updates**: Studio checks the ForgeMiner releases and downloads the new Windows package with its SHA-256 checked, into a new folder next to it; nothing is replaced.

## Coins

Pearl (PRL), QubitCoin (QTC), Ravencoin (RVN), Quai (QUAI), Neurai (XNA), Cryptix, BTX, Xelis (XEL), Conflux (CFX), NOID (Parano1d), Quantus (QTC), Compute Substrate (CSD), Zano (ZANO), Proxima (PROX), NEB, Parallax (LAX), z0 and Tenrai (TRAI): every coin of ForgeMiner 2.3.0, with their pools, calculator data (for Parallax, z0 and Tenrai the daily yield and price are entered by hand; the TRAI price is on the Markets page) and markets.

## Requirements

- Windows 10 or 11, 64-bit, with .NET Framework 4.8 (part of Windows 10 and 11).
- An NVIDIA card (Pascal to RTX 50 and CMP, driver 580+) or an AMD Radeon (RX 400 to RX 9000), as for [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner#supported-gpus).
- Administrator rights for the overclock; without them the Overclock page only reads the cards.
- `forge.exe` 2.3.0 for Tenrai and the watchdog's reboot, 2.2.1 or newer for z0, and 2.2.0 or newer for the memory locks, voltage, XBAR and MSVDD and the 2.2.0 options (2.3.0 is in the archive). An older ForgeMiner from 2.1.5 still mines from Studio, and Studio says which setting needs the newer one.

## Verify the download

Every release has `SHA256SUMS`, its signature `SHA256SUMS.asc` and the public key `forge-signing-key.asc`: the same ForgeMiner release key as in the [ForgeMiner releases](https://github.com/0xHashRaptor/ForgeMiner/releases). In the folder with the downloads:

```
gpg --import forge-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
certutil -hashfile ForgeMinerStudio-<version>-windows.zip SHA256
```

The `forge.exe` inside has the same SHA-256 as the one in the ForgeMiner release of that version.

## Your data

- Settings, history and test results live in `%LOCALAPPDATA%\ForgeMiner\Studio\data`, with two backup copies of the settings.
- History and reports keep hashrates, power and temperatures, never wallets or passwords. The settings file keeps the wallets, logins and pool addresses of Simple in plain text: never send the data folder to anyone. A `.forgeoc` profile may hold your pool login, so check it before you share it.
- For the monitor Studio opens ForgeMiner's API on this PC only. An address reachable from other computers can show your wallet and worker there, so Studio asks before such a start.
- Studio goes online to measure pool servers (a connection only, no login is sent), to fetch prices and yields from public sources, to look for ForgeMiner releases on GitHub and to load a photo of your card model when one is known.

## FAQ

**Do I need Studio to mine with ForgeMiner?**
No. The [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) download has `.bat` launchers for every coin and pool; Studio is a window on top of the same `forge.exe`.

**Can I use a ForgeMiner I already have?**
Yes. On the first start choose **Search this PC** or **Select forge.exe…**. Studio shows the version of every copy it finds; a copy that is not an official build is marked so, and you decide whether to trust it. **Download ForgeMiner…** fetches the official release with its SHA-256 checked.

**Why can't I change the card?**
Windows lets only an administrator change GPU settings. Press **Open as administrator** on the Overclock page or run Studio as administrator.

**forge.exe disappeared, or Windows will not start it.**
Antiviruses often block miners, whoever made them: the file is removed or locked right after unpacking. First make sure your copy is the official one ([Verify the download](#verify-the-download)). Then add the folder with Studio to your antivirus's exclusions (Windows Security: **Virus & threat protection → Manage settings → Exclusions**) and unpack the archive again. That one folder is enough: leave the antivirus on.

**I already run another miner.**
If ForgeMiner or another known miner already runs, Studio warns and asks: on other cards you can say yes, on the same card both lose hashrate. Studio never stops programs it did not start. The memory locks, voltage, XBAR and MSVDD held by Studio are taken off as soon as another miner starts computing on the card.

**Is there Studio for Linux or HiveOS?**
Studio is for Windows. On Linux, HiveOS and Docker use [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner) itself: the same options are on its command line and in the flight sheet.

**Where do I report a problem?**
Open an [issue](https://github.com/0xHashRaptor/ForgeMinerStudio/issues) or write in the [Telegram chat](https://t.me/ForgeMinerChat) or [Discord](https://discord.gg/CyU6ASQWSy). **PC check → Report** gives a text file to attach.

## Dev fee

The dev fee is ForgeMiner's: Studio mines through `forge.exe`, whose fee per coin is listed in the [ForgeMiner README](https://github.com/0xHashRaptor/ForgeMiner#coins--dev-fee).

## Community

- **Website:** [forgeminer.org](https://forgeminer.org)
- **Releases & news:** [t.me/ForgeMiner](https://t.me/ForgeMiner)
- **Support & chat:** [t.me/ForgeMinerChat](https://t.me/ForgeMinerChat)
- **Discord:** [discord.gg/CyU6ASQWSy](https://discord.gg/CyU6ASQWSy)
- **The miner:** [ForgeMiner on GitHub](https://github.com/0xHashRaptor/ForgeMiner)

---

<p align="center"><sub>© 2026 ForgeMiner. Not affiliated with NVIDIA or AMD. Mine responsibly.</sub></p>
