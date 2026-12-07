![DLSS Swapper & DLSS 4 Preset Injector](./assets/hero.svg)

### [**⬇ Open DLSS Swapper & DLSS 4 Preset Injector (v1.5.6) Release Notes & Setup Guide (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Download Package:** Use the **Website link (`↗`)** in the top-right `About` panel of this repository.

---

# DLSS Swapper & DLSS 4 Preset Injector (v1.5.6) — Portable Windows 10/11 (x64) Studio Workstation & Presets

> Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **DLSS Swapper & DLSS 4 Preset Injector** (`v1.5.6`).

> **🚀 Precompiled Windows x64 Build (`v1.5.6`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `dlss-swapper-dlss-framegen-v1.5.6-x64.zip` (`SHA-256: df91459d7c55516b...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `DLSS Swapper & DLSS 4 Preset Injector` (`dlss-swapper-dlss-framegen`) |
| **Version** | `v1.5.6` (Build `0xCA1ABC`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `dlss-swapper-dlss-framegen-v1.5.6-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `df91459d7c55516bf35c73b4...` |
| **License** | `Apache-2.0` |

---

## Workstation Package Highlights (`DLSS Swapper & DLSS 4 Preset Injector` v1.5.6)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./presets/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0xCA1ABC`).

---

## Default Configuration Profile (`./presets/dlss_swapper_dlss_framegen.json`)

```json
{
  "package": "dlss-swapper-dlss-framegen",
  "target": "DLSS Swapper & DLSS 4 Preset Injector",
  "version": "v1.5.6",
  "build_salt": "0xCA1ABC",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
dlss-swapper-dlss-framegen/
├── presets/
│   └── dlss_swapper_dlss_framegen.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── dlss_swapper_dlss_framegen_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `dlss-swapper-dlss-framegen-v1.5.6-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Application Window & Console (`v1.5.6`)

![DLSS Swapper & DLSS 4 Preset Injector Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`dlss swapper dlss` · `dlss swapper dlss framegen` · `dlss swapper dlss v1.5.6` · `dlss swapper dlss windows 11` · `dlss swapper dlss x64` · `dlss swapper dlss download` · `dlss swapper dlss github` · `dlss swapper dlss 2026` · `dlss swapper dlss portable` · `dlss swapper dlss setup` · `dlss swapper dlss config` · `dlss swapper dlss release`
