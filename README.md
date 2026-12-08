# 🎮 Setting NVIDIA Profile — AFRICANO

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)
![GPU](https://img.shields.io/badge/GPU-NVIDIA-76B900?style=for-the-badge&logo=nvidia)
![Release](https://img.shields.io/github/v/release/africano213/Setting-nvidia-profile?style=for-the-badge&color=success)

A custom **NVIDIA Profile Inspector** configuration package (`AFRICANOV1.nip`) tuned for low latency, smooth frame pacing, and gaming performance.

---

## 📋 Requirements

- **OS:** Windows 10 / Windows 11 (64-bit)
- **GPU:** NVIDIA GeForce GPU with up-to-date NVIDIA drivers installed
- **Tools:** **WinRAR** or **7-Zip** (to extract `.rar` archives)

---

## 📦 Package Contents

Inside `AFRICANO_Nvidia_Inspector_Profiles.rar` (`Nvidia Inspector Profiles/`):
- `AFRICANOV1.nip` — Custom NVIDIA Driver Profile configuration
- `nvidiaProfileInspector.exe` — NVIDIA Profile Inspector utility
- `README.md` — Included notes

---

## 🚀 Download & Installation

1. **Download** [`AFRICANO_Nvidia_Inspector_Profiles.rar`](https://github.com/africano213/Setting-nvidia-profile/blob/main/AFRICANO_Nvidia_Inspector_Profiles.rar) directly from the repository (or check [**Releases**](https://github.com/africano213/Setting-nvidia-profile/releases)).
2. **Extract** the archive using **WinRAR** or **7-Zip**.
3. **Backup Current Settings (Recommended):**
   - Run `nvidiaProfileInspector.exe` as **Administrator**.
   - Click the **Export current profile** icon in the top toolbar to save a backup of your existing configuration.
4. **Import & Apply the Profile:**
   - Click the **Import profile(s)** icon in the top toolbar (or drag and drop `AFRICANOV1.nip` onto the window).
   - Select `AFRICANOV1.nip` and click **Open**.
   - Click **Apply changes** in the top-right corner.

---

## 🔄 Restoring Default Settings

If you ever want to revert the changes:
- Import your previously exported backup `.nip` file, **or**
- Click **Restore current profile to NVIDIA defaults** (the green NVIDIA icon in the top toolbar of `nvidiaProfileInspector.exe`) and click **Apply changes**.

---

## ⚠️ Note
- It is recommended to **export/backup your current NVIDIA profile** and create a **Windows System Restore Point** before applying any driver configuration changes.
