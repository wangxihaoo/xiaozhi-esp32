# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

XiaoZhi ESP32 is an open-source AI voice chatbot firmware supporting 113+ hardware boards built on ESP-IDF v5.5+. It implements a real-time audio pipeline with AEC/VAD, OPUS compression, and cloud LLM integration via WebSocket or MQTT+UDP protocols.

## Build System

**Prerequisites**: ESP-IDF v5.5 or later must be installed and sourced.

```bash
# Configure target chip and board type
idf.py set-target esp32s3
idf.py menuconfig  # Navigate to "Board Type" to select your board

# Build
idf.py build

# Flash
idf.py flash

# Build and package a release variant (used by CI)
python scripts/release.py <board_name> --name <variant_name>

# List all available board variants
python scripts/release.py --list-boards --json

# Create merged binary (for single-file flashing)
idf.py merge-bin
```

There is no lint or test command — the project relies on code review for style (Google C++ Code Style) and CI builds for validation.

## Architecture

### Entry Point
`main/main.cc` → `app_main()` initializes NVS, creates the `Application` singleton, calls `Initialize()` then `Run()` (which never returns).

### Core Systems

**Application** (`main/application.cc`): Central event-driven controller managing the main FreeRTOS event loop, state transitions, and coordination between all subsystems.

**Device State Machine** (`main/device_state_machine.cc`): Strict state transitions (Idle → Listening → Processing → Speaking → etc.) using an observer pattern.

**Audio Pipeline** (`main/audio/`): Three parallel FreeRTOS tasks:
- `AudioInputTask`: reads PCM from codec HAL
- `OpusCodecTask`: encodes/decodes OPUS
- `AudioOutputTask`: sends decoded audio to speaker
- Wake-word detection (offline, via ESP-SR) runs concurrently and triggers state changes.

**Protocols** (`main/protocols/`):
- `websocket_protocol.cc`: streaming audio over WebSocket
- `mqtt_protocol.cc`: MQTT + UDP hybrid protocol

**MCP Server** (`main/mcp_server.cc`): Model Context Protocol implementation for device-side tool control (Speaker, LED, Servo, GPIO) and cloud-side LLM capability extensions.

**Display** (`main/display/`): Backends for OLED, raw LCD, and LVGL-based displays with emoji/GIF support.

**Board Abstraction** (`main/boards/`): ~113 board directories each with `config.json` (build config) and `board.cc` (hardware init). Shared board logic lives in `main/boards/common/` (WiFi, 4G modems, power management, buttons, cameras).

### Board Configuration System
Each board in `main/boards/<board_name>/` has:
- `config.json`: specifies chip target, variant names, and `sdkconfig_append` overrides
- `board.cc`: implements board-specific hardware initialization

`main/CMakeLists.txt` maps the `CONFIG_BOARD_TYPE_*` Kconfig option to select the correct board directory, fonts, emoji sets, and codec configs at build time. `main/Kconfig.projbuild` defines the board selection menu (~833 lines).

### Partition Layout
Current partition scheme is `v2` (in `partitions/v2/`): NVS, OTA data, PHY init, two 4MB OTA app partitions, and an 8MB Assets partition. Variants exist for 8MB/16MB/32MB flash. v1 and v2 are not compatible.

### Key Dependencies (`main/idf_component.yml`)
- `esp-sr`: offline wake-word detection
- `lvgl` 9.2.2: graphics for LCD displays
- `esp-ml307` / `esp-nt26`: 4G modem support
- `esp_lcd_*`: LCD panel drivers
- `esp_audio_*`: audio processing (AEC, VAD)

## Adding a New Board
See `docs/custom-board.md`. The short version:
1. Create `main/boards/<new_board>/` with `config.json` and `board.cc`
2. Add the board entry to `main/Kconfig.projbuild`
3. Add source file registration in `main/CMakeLists.txt`

## CI/CD
`.github/workflows/build.yml` uses `espressif/idf:release-v5.5` container. On PRs, it only builds affected boards (based on which files changed). On push to `main`, it builds all variants in parallel. Each build artifact is a zipped `merged-binary.bin`.

## Key Scripts

| Script | Purpose |
|--------|---------|
| `scripts/release.py` | Build and package firmware variants |
| `scripts/gen_lang.py` | Generate language configuration headers |
| `scripts/build_default_assets.py` | Build default asset packages |
| `scripts/audio_debug_server.py` | Audio debugging utility |
