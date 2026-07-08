# Changelog

All notable changes to Thakhin OS are documented here.
Format based on [Keep a Changelog](https://keepachangelog.com/).

## [1.0] — "Thakin Gyi" — 2026-07-08

The first official release of Thakhin OS (သခင် OS) — Anti-Tarzan Community Edition.

### Added
- **Base:** Debian 12 (bookworm) live/installable system built with `live-build`.
- **Architectures:** amd64 (BIOS + UEFI hybrid) and arm64 (UEFI, Apple Silicon via UTM).
- **Desktop:** XFCE with the Fluent (Windows 11) GTK + icon theme, bottom Windows-style
  taskbar (Start menu, tray, clock), window controls on the right, xfwm4 compositing.
- **Conky** desktop widget: chairman, slogan, live system stats, rotating Burmese fun-fact.
- **Installer:** Calamares with a custom gold/dark theme and a 22-slide animated fun-fact
  & quiz slideshow (မြို့သားသခင် vs တာဇံ).
- **Developer toolchain:** VS Code, Git/gh, Docker + Compose, build-essential/gdb/clang/
  llvm/cmake, Python 3, Node.js, Go, Java + Maven, PHP + Composer, Ruby, Rust, DB clients,
  neovim/tmux, ripgrep/fd/fzf/bat, and more.
- **Security arsenal (best-effort, Kali/Parrot-style):** nmap, Wireshark, Metasploit,
  aircrack-ng, John, Hashcat, sqlmap, gobuster/ffuf, WPScan, OWASP ZAP, Sliver, Empire,
  BloodHound, Amass/subfinder, radare2, Ghidra, Volatility3, Tor/proxychains, and more.
- **`thakhin` command culture:** `thakhin` as the blessed `sudo` (real sudo kept), themed
  Burmese sudo lecture, ☸ gold prompt, `thakhin-arsenal`, `thakhin-facts`, `tarzan-check`.
- **Myanmar language:** Padauk / Noto Myanmar fonts, ibus-m17n, and a fontconfig fallback
  so Burmese renders in the terminal.
- **Branding:** Buddhist flag + MTC seal + Chairman Win Ko Ko Latt across the boot splash,
  Plymouth, LightDM greeter, wallpapers, MOTD, and OS identity; offline copy of
  winkokolatt.me as the Firefox homepage.
- **Live login** baked at build time (`thakhin` / `thakhin`) so the live desktop is always
  reachable.

### Notes
- Auto-login does not currently engage on the live image; log in with `thakhin` / `thakhin`
  (a login screen is on-theme for the Windows-11 look). This is a known item for a future
  release.
- Offensive-security tools are for authorized testing / CTF / education only.
