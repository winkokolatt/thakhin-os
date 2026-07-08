<div align="center">

# ☸ Thakhin OS · သခင် OS

### 1.0 — Anti-Tarzan Community Edition

**A Debian-based Linux distribution by the တောသားနှိမ်နင်းရေးအသင်း (Anti-Tarzan Association)**
_Maintained by Chairman **Win Ko Ko Latt** (AnonyLatt Dept.) · MTC approved_

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-D4AF37.svg)](LICENSE)
[![Base: Debian 12](https://img.shields.io/badge/base-Debian%2012%20bookworm-A81D33.svg)](https://www.debian.org/)
[![Arch: amd64 · arm64](https://img.shields.io/badge/arch-amd64%20%2B%20arm64-333.svg)]()
[![Desktop: XFCE](https://img.shields.io/badge/desktop-XFCE%20(Windows%2011%20vibe)-1c99f3.svg)]()
[![Website](https://img.shields.io/badge/web-winkokolatt.me-D4AF37.svg)](https://winkokolatt.me)

**“အမျိုးကိုစောင့်၊ ဘာသာကိုစောင့်၊ သာသနာကိုစောင့် — Data ကိုလည်းစောင့်”**

</div>

---

## What is Thakhin OS?

Thakhin OS (သခင် OS) is a free and open-source, **Debian 12 (bookworm)** based Linux
distribution — the official digital weapon of the Anti-Tarzan movement. It ships a
familiar **Windows 11-style** desktop on top of XFCE, a complete developer toolchain,
a Kali/Parrot-style security arsenal, full **Myanmar (Burmese)** language support, and
branding — from the boot loader to the desktop — around Chairman **Win Ko Ko Latt** and
the တောသားနှိမ်နင်းရေးအသင်း.

It is built with Debian [`live-build`](https://wiki.debian.org/DebianLive) and installs
to real hardware or a VM via the **Calamares** graphical installer (which features a
fun-fact & quiz slideshow along the way).

> ℹ️ **About the theme:** Thakhin OS is a satirical / community project. The persona,
> slogans, and "fun facts" are part of the winkokolatt.me universe. The underlying
> system is a genuine, fully-functional Debian derivative.

## ✨ Features

| Area | What you get |
|---|---|
| **Desktop** | XFCE with the **Fluent (Windows 11)** theme, bottom taskbar + Start menu, window controls on the right, Conky widget, gold/dark မဘသ palette |
| **Dev toolchain** | VS Code, Git/GitHub CLI, Docker + Compose, build-essential/gdb/clang/llvm/cmake, Python 3, Node.js, Go, Java (+Maven), PHP (+Composer), Ruby, Rust, DB clients, neovim/tmux, ripgrep/fd/fzf/bat |
| **Security arsenal** | Kali/Parrot-style: nmap, Wireshark, Metasploit, aircrack-ng, John, Hashcat, sqlmap, gobuster, WPScan, ZAP, Sliver, BloodHound, Amass, radare2, Ghidra, Volatility3, Tor/proxychains … (`thakhin-arsenal` lists them). **For authorized testing / CTF / education only.** |
| **Myanmar** | Padauk / Noto Myanmar fonts, `ibus-m17n` keyboard, Burmese renders in the terminal too |
| **Culture** | `thakhin` replaces `sudo` (real sudo kept), `thakhin-facts`, `tarzan-check` certification quiz, ☸ prompt |
| **Branding** | Buddhist flag + MTC seal + chairman across boot splash, Plymouth, greeter, wallpapers; offline copy of winkokolatt.me as the Firefox homepage |
| **Architectures** | **amd64** (BIOS + UEFI) for PC / Windows / Intel Mac, and **arm64** (UEFI) for Apple Silicon Macs via UTM |

## ⬇️ Download

Pre-built ISOs (v1.0 "Thakin Gyi", ~4 GB each):

| Edition | For | Download |
|---|---|---|
| **amd64** | PC / Windows / Intel Mac / VirtualBox | [Google Drive](https://drive.google.com/file/d/1BDuOwynrHaC3FV-MeWb2bh0i1NxaLkCM/view?usp=sharing) |
| **arm64** | Apple Silicon (M1–M4) via UTM | [Google Drive](https://drive.google.com/file/d/1v6MzOjg27WprlgRMGyN8BlqRAde31lAE/view?usp=sharing) |

**SHA256**
```
028bb8d8a214180cec5d654cb332374813390b17f5ccf7dd32214a3ed74e2769  ThakhinOS-1.0-amd64.iso
8e95f7c4d0ffad0e93d3a56d13dff5d7de3029f8eced539454b0b54c71fc6ed7  ThakhinOS-1.0-arm64.iso
```

Full download page + install guides: **https://winkokolatt.me/downloads/thakhin-os-community-edition/**

### Live login
```
username: thakhin
password: thakhin      (root password is also: thakhin)
```
The installed system uses the account you create in the Calamares installer.

## 💿 Install

- **VirtualBox / VMware (amd64):** New VM → Linux / Debian (64-bit), 4 GB+ RAM, 25 GB+ disk,
  attach the amd64 ISO, boot → *Thakhin OS 1.0 Live* → log in → **Install Thakhin OS**.
- **USB (real PC):** write the amd64 ISO with Rufus / balenaEtcher / `dd`, boot (BIOS or UEFI).
- **Apple Silicon Mac (arm64):** UTM → Virtualize → Linux → boot the arm64 ISO.

## 🔨 Build from source

Requires **Docker**. The build runs Debian `live-build` inside a privileged
`debian:bookworm` container of the matching platform.

```sh
git clone https://github.com/winkokolatt/thakhin-os.git
cd thakhin-os
./build.sh amd64     # PC / Intel Mac   (native on x86, ~30 min)
./build.sh arm64     # Apple Silicon    (native on an arm64 host; emulated on x86)
```

The ISO + `.sha256` land in `dist/`. On an Apple Silicon Mac, `arm64` builds natively
(fast); on an x86 host it's emulated (slower — needs `tonistiigi/binfmt --install arm64`).

Layout:
```
build.sh                    host launcher (Docker, per-arch)
container/build-inside.sh   in-container: tooling → art → live-build (arch-aware)
container/gen-art.sh        wallpapers / splash / installer slides from branding assets
config/package-lists/       desktop + dev + security + firmware
config/hooks/normal/        os-release, security arsenal, thakhin culture, autologin,
                            Fluent theme, Calamares, Plymouth, VS Code, desktop
config/includes.chroot/     everything shipped verbatim into the OS
dist/                       ISO output (git-ignored)
```

## 🤝 Contributing

Contributions are welcome — see **[CONTRIBUTING.md](CONTRIBUTING.md)** and our
**[Code of Conduct](CODE_OF_CONDUCT.md)**. File bugs / ideas via the issue templates,
and open pull requests against `main`.

## 🔐 Security

The bundled offensive-security tools are for **authorized testing, CTF, and education
only**. To report a vulnerability in Thakhin OS itself, see **[SECURITY.md](SECURITY.md)**.

## 📜 License

Thakhin OS's build configuration and scripts are licensed under the
**GNU General Public License v3.0** — see [LICENSE](LICENSE). Bundled software (Debian,
XFCE, and all packages) remains under its own respective licenses.

## 🙏 Credits

- **Chairman Win Ko Ko Latt** (သခင်ကြီး / AnonyLatt Dept.) — creator & lead maintainer
- **တောသားနှိမ်နင်းရေးအသင်း** (Anti-Tarzan Association) — QA & field testing
- **မြန်မာနိုင်ငံတောသားကောင်စီ (MTC)** — official endorsement
- The **Debian Project**, **XFCE**, **Calamares**, **Kali/Parrot** communities, and all
  upstream free-software authors who make this possible.

<div align="center">

**မဘသ · တောသားနှိမ်နင်းရေးအသင်း · winkokolatt.me**

</div>
