# Lenovo IdeaPad AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-2-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo IdeaPad AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo IdeaPad 15 ALC7 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-15-ALC7-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-15-alc7-efi/) |
| **Lenovo IdeaPad Gaming 3 15ACH6** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-IdeaPad-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-IdeaPad-Gaming-3-15ACH6-EFI.7z) · [Details](https://ocboot.com/lenovo-ideapad-gaming-3-15ach6-efi/) |

## Model Notes & BIOS Settings

### Lenovo IdeaPad Gaming 3 15ACH6

In the BIOS, set the graphics mode to Switchable/Hybrid Graphics and disable Secure Boot.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-IdeaPad-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
