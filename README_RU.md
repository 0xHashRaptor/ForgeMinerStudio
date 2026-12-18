# ForgeMiner Studio

Программа для Windows к [ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner): выбери монету, пул и кошелёк и
запусти майнинг без батников, следи за каждой картой вживую, разгоняй с майнингом и без, смотри, сколько приносит каждая
монета на твоих картах.

**[English](README.md)**

> Studio выходит вместе с каждым релизом ForgeMiner, и номер версии у неё тот же, что у ForgeMiner в её архиве.

## Скачать

[Релизы](../../releases) → `ForgeMinerStudio-<версия>-windows.zip`. Распакуй в любую папку и
запусти `ForgeMinerStudio.exe`.

Внутри — официальный пакет ForgeMiner для Windows без изменений, рядом с `forge.exe` добавлена Studio: у `forge.exe` тот
же SHA-256, что в [релизе ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/releases) этой версии. Папки монет с
батниками работают как раньше.

## Проверка

В каждом релизе есть `SHA256SUMS` и `SHA256SUMS.asc`, подписанные ключом релизов ForgeMiner (`forge-signing-key.asc` в
релизах ForgeMiner):

```
gpg --import forge-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
certutil -hashfile ForgeMinerStudio-<версия>-windows.zip SHA256
```

## Что умеет

- **Запуск в пару кликов.** Монета, пул и кошелёк на одной странице. В «Подробно» всё, что есть в ForgeMiner: пулы со
  всеми серверами и портами, NEB со второй монетой, параметры запуска. Результат можно сохранить батником.
- **Всё о картах.** Хешрейт, шары, мощность, температуры и кулеры каждой карты, история и сравнение запусков.
- **Разгон как в привычных программах — с майнингом и без.** Смещения ядра и памяти, лимит мощности, кулеры и локи частот
  каждой карты. Режимы памяти 405 / 810, напряжение ядра NVIDIA, XBAR и MSVDD даёт сам ForgeMiner (`forge.exe` 2.2.0 и
  новее): Studio применяет их, пока карта в простое или в игре, а для майнинга они задаются в запуске ForgeMiner и
  держатся весь майнинг.
- **Калькулятор и биржи.** Доход по каждой монете от твоего замеренного хешрейта и ватт, цены с открытых бирж.
- **Обновления.** Studio проверяет релизы ForgeMiner и скачивает новый пакет для Windows со сверкой SHA-256.

## Требования

- Windows 10 или 11, 64 бит, с .NET Framework 4.8 (входит в Windows 10 и 11).
- Видеокарта NVIDIA (драйвер 580+) или AMD Radeon — как для ForgeMiner.
- Права администратора для разгона.

## Комиссия

Комиссия — ForgeMiner: Studio майнит через `forge.exe`, комиссия по монетам указана в
[README ForgeMiner](https://github.com/0xHashRaptor/ForgeMiner/blob/main/README_RU.md).

## Сообщество

[forgeminer.org](https://forgeminer.org) · [Telegram](https://t.me/ForgeMiner) · [Discord](https://discord.gg/CyU6ASQWSy)
