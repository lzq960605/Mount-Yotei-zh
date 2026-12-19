# Mount Yotei - Simplified Chinese menu patch

This branch provides a Simplified Chinese source patch for the upstream **v0.1.5b** release
(Game build **PPSA26344 / 02.002.000**, not verified on console).

## How to use

1. Download `Mount-Yotei-v0.1.5b-source.zip` from the [upstream release](https://github.com/Ghozt910/Mount-Yotei/releases/tag/v0.1.5b) and extract it.
2. From the repository root run:

   ```sh
   python zh-CN/translate.py "work/ghost-menu" "zh-patch"
   ```

3. Copy the seven generated files into `work/ghost-menu/` (overwriting the English originals).
4. Rebuild following [BUILDING.md](BUILDING.md) (`bash work/ghost-menu/build.sh`, then `bash work/ghost-menu/verify.sh`).

## Covered

- 262 strings in 7 files: `menu-model.h`, `menu-help.h`, `inventory-names.h`, `inventory-menu.h`,
  `weapon-catalog.h`, `auto-fight-text.h`, `ghozt-walker.h`.
- Not translated: item names and descriptions in `unlock-catalog.h`, backend notifications, logs and text baked into images.

See [README.md](README.md) (Chinese) for details.
