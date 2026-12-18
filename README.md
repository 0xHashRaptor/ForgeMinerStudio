# ForgeMiner Studio

A Windows app for [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner): pick a coin, a pool and a wallet and start
mining without batch files, watch every card live, overclock with or without mining, and see what each coin earns on
your cards.

**[Русская версия](README_RU.md)**

> Studio comes out with every ForgeMiner release and has the same version number as the ForgeMiner inside its download.

## Download

[Releases](../../releases) → `ForgeMinerStudio-<version>-windows.zip`. Unpack it anywhere and
run `ForgeMinerStudio.exe`.

The archive is the official ForgeMiner Windows package, unchanged, with Studio added next to `forge.exe`:
`forge.exe` has the same SHA-256 as in the [ForgeMiner release](https://github.com/0xHashRaptor/ForgeMiner/releases)
of that version. The coin folders with their `.bat` launchers work as before.

## Verify

Every release has `SHA256SUMS` and `SHA256SUMS.asc`, signed with the ForgeMiner release key
(`forge-signing-key.asc` in the ForgeMiner releases):

```
gpg --import forge-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
certutil -hashfile ForgeMinerStudio-<version>-windows.zip SHA256
```

## What it does

- **Start mining in a few clicks.** Coin, pool and wallet on one page. The Detailed view has everything ForgeMiner
  offers: pools with every server and port, NEB with a second coin, launch options. Save the result as a `.bat` to run
  later.
- **Watch the cards.** Hashrate, shares, power, temperatures and fans per card, with history and a comparison of runs.
- **Overclock like in any GPU tool, with or without mining.** Core and memory offsets, power limit, fans and clock
  locks per card. The memory modes 405 / 810, NVIDIA core voltage, XBAR and MSVDD come from ForgeMiner itself
  (`forge.exe` 2.2.0 or newer): Studio applies them while the card idles or runs a game; for mining they go into the
  ForgeMiner launch, where they hold for the whole run.
- **Calculator and markets.** What each coin earns from your measured hashrate and power, with prices from public
  markets.
- **Updates.** Studio checks the ForgeMiner releases and downloads the new Windows package with its SHA-256 checked.

## Requirements

- Windows 10 or 11, 64-bit, with .NET Framework 4.8 (part of Windows 10 and 11).
- An NVIDIA (driver 580+) or AMD Radeon card, as for ForgeMiner.
- Administrator rights for the overclock.

## Dev fee

The dev fee is ForgeMiner's: Studio mines through `forge.exe`, whose fee per coin is listed in the
[ForgeMiner README](https://github.com/0xHashRaptor/ForgeMiner#coins--dev-fee).

## Community

[forgeminer.org](https://forgeminer.org) · [Telegram](https://t.me/ForgeMiner) · [Discord](https://discord.gg/CyU6ASQWSy)
