# zemu

A fast, cross-platform retro 16-bit styled frontend for [libretro](https://www.libretro.com/) cores written in Rust.

![zemu retro 16-bit GUI](assets/screenshot.png)

## Features

- **Retro Pixel-Art GUI**: Draggable, resizable multi-window desktop, animated backgrounds (Snow, Water, Burn, Smoke), widescreen support, customizable colors, and full mouse + keyboard navigation.
- **Built-in Core Downloader**: Fetch and install libretro cores directly from the Buildbot (`GAME -> GET CORES`), plus ZIP ROM extraction and contentless core support.
- **GPU Rendering & Shaders**: Cross-platform OpenGL renderer (`glutin` + `glow`) with 9 GPU filters (Scanlines, Interpolation, Scale2x, SuperEagle, CRT Phosphor, Greyscale) and zero-readback hardware FBO support (`SET_HW_RENDER`).
- **Full Libretro Input & Rumble**: Keyboard, mouse, lightgun, pointer, dual-analog, and cross-platform physical gamepads (`gilrs`) with interactive remapping and force-feedback rumble.
- **Save States, Rewind & Cheats**: 10 save-state slots with thumbnails, rolling rewind buffer, persistent `.cht` cheats, interactive RAM Cheat Search (`CHEAT -> SEARCH`), per-core options, and multi-disc control.
- **Audio & Netplay**: Low-latency `cpal` audio with Dynamic Rate Control (DRC), PNG screenshots, and TCP Host/Join 2-player lockstep Netplay.

## Building & Running

Requires Rust (`cargo`). On Linux, install ALSA and udev development headers (e.g. `alsa-lib-devel systemd-devel` on Fedora, or `libasound2-dev libudev-dev` on Debian/Ubuntu).

```bash
cargo run --release
```

You can also launch a core and ROM directly from the CLI:

```bash
cargo run --release -- -L /path/to/core_libretro.so /path/to/game.zip
```

## Hotkeys

| Key | Action |
| --- | --- |
| `Esc` | Toggle GUI |
| `F2` / `F3` / `F4` | Save State / Pick State / Load State |
| `Tab` | Fast Forward (hold) |
| `Backspace` | Rewind (hold) |
| `F7` / `F8` | Pause Toggle / Frame Step |
| `F12` | Save PNG Screenshot |
| `Alt+Enter` | Toggle Fullscreen |
