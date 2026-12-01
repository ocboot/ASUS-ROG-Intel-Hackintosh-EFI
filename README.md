# ASUS ROG Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-7-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS ROG Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS ROG GL552JX FX50J JK ZX50J** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-GL552JX-FX50J-JK-ZX50J-EFI.7z) · [Details](https://ocboot.com/asus-rog-gl552jx-fx50j-jk-zx50j-efi/) |
| **ASUS ROG GL552VW VX FX-PRO ZX50VW N552VW** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-GL552VW-VX-FX-PRO-ZX50VW-N552VW-EFI.7z) · [Details](https://ocboot.com/asus-rog-gl552vw-vx-fx-pro-zx50vw-n552vw-efi/) |
| **ASUS ROG GL553VD FX53VD ZX53VD GL753VD FX73VD** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-GL553VD-FX53VD-ZX53VD-GL753VD-FX73VD-EFI.7z) · [Details](https://ocboot.com/asus-rog-gl553vd-fx53vd-zx53vd-gl753vd-fx73vd-efi/) |
| **ASUS ROG Strix G15-G512** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Strix-G15-G512-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-g15-g512-efi/) |
| **ASUS ROG Strix G531 G731** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Strix-G531-G731-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-g531-g731-efi/) |
| **ASUS ROG Strix Scar GL503GE GL703GE** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-Strix-Scar-GL503GE-GL703GE-EFI.7z) · [Details](https://ocboot.com/asus-rog-strix-scar-gl503ge-gl703ge-efi/) |
| **ASUS ROG ZX60VM FX502VM GL502VS GTX-1060** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases/download/latest/ASUS-ROG-ZX60VM-FX502VM-GL502VS-GTX-1060-EFI.7z) · [Details](https://ocboot.com/asus-rog-zx60vm-fx502vm-gl502vs-gtx-1060-efi/) |

## Model Notes & BIOS Settings

### ASUS ROG GL552VW VX FX-PRO ZX50VW N552VW

External display output works.

Trackpad may not work.

Updating to the latest BIOS is recommended. Be sure to go to BIOS -> Advanced -> Graphics Configuration and set DVMT Pre-Allocated to 64-256MB (256MB recommended).

iGPU and audio work (if restarting from Windows into macOS results in no audio, shut down completely and cold-boot into macOS).

### ASUS ROG GL553VD FX53VD ZX53VD GL753VD FX73VD

Bluetooth does not work.

Trackpad does not work.

iGPU, audio, Ethernet, battery readout, and webcam work.

### ASUS ROG Strix G15-G512

Compatible with: G15 G512LI / LV

### ASUS ROG Strix G531 G731

ASUS ROG Strix Scar III Plus 9th-gen laptop running macOS Ventura 13.0 with a 144Hz-240Hz display.

Compatible with: ROG Strix G531/G731 (Scar III / Strix Hero III) laptops.

### ASUS ROG ZX60VM FX502VM GL502VS GTX-1060

All models with VM or VS suffixes have dGPU-only display routing, meaning no iGPU is available.

The iGPU is disabled on this laptop, leaving only the GTX 1060 dGPU, so it only supports up to macOS 10.13.6 High Sierra.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-ROG-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
