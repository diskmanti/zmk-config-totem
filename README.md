# ZMK config for TOTEM

ZMK firmware for the [TOTEM](https://github.com/GEIGEIGEIST/TOTEM) (38 keys, Seeed XIAO BLE), ported from my Corne Vial layout.

## Layers

| # | Layer  | Activation                          |
|---|--------|-------------------------------------|
| 0 | Base   | QWERTY with home-row mods (⌘ ⌥ ⌃ ⇧)  |
| 1 | Sym    | Hold `Backspace` or `Space` thumb   |
| 2 | Num    | Hold `Enter` thumb (F-keys, numbers) |
| 3 | Nav    | Hold `Tab` thumb (arrows, mouse, cut/copy/paste, bootloader) |
| 4 | Device | Hold `Sym` + `Num` together (Bluetooth, media) |

![Keymap](keymap-drawer/totem.svg)

The drawing is regenerated automatically by [keymap-drawer](https://github.com/caksoylar/keymap-drawer) whenever `config/totem.keymap` changes (`.github/workflows/draw-keymap.yml`).

## Home-row mods

Tuned to avoid misfires: a mod only activates when the next key is on the opposite hand (or a thumb), and never while typing fast (150 ms idle required). Hold time 280 ms.

## Build & flash

1. Push to `main`. GitHub Actions builds the firmware (`.github/workflows/build.yml`).
2. Download the `firmware` artifact from the Actions run.
3. Double-tap reset on each XIAO and copy `totem_left` / `totem_right` `.uf2` to the drive that appears.

Once flashed, the `BOOT` keys on the Nav layer (top-left / top-right) put each half into bootloader mode.

The left half is built with ZMK Studio enabled for live keymap editing over USB.
