# Contributing to Thakhin OS (သခင် OS)

ကျေးဇူးတင်ပါသည် — thank you for helping build the Anti-Tarzan community's OS! 🎉
Contributions of all kinds are welcome: packages, theming, Burmese localization,
fun-facts/quiz content, documentation, bug reports, and testing.

## Ways to contribute

- **🐛 Report a bug** — use the *Bug report* issue template. Include the ISO edition
  (amd64/arm64), how you booted it (VirtualBox / UTM / USB), and what happened.
- **💡 Suggest a feature** — packages to add, theme tweaks, new `thakhin-facts`, quiz
  questions, etc. Use the *Feature request* template.
- **🔧 Send a pull request** — see the workflow below.
- **🌍 Localization** — improve the Burmese strings in `config/includes.chroot`.
- **🧪 Test** — try the ISOs on real hardware / VMs and tell us what works.

## Development setup

You need **Docker** (Docker Desktop on macOS/Windows, or `docker.io` on Linux) and
~40 GB free disk. Then:

```sh
git clone https://github.com/winkokolatt/thakhin-os.git
cd thakhin-os
./build.sh amd64        # or: ./build.sh arm64
```

The build runs Debian `live-build` inside a privileged `debian:bookworm` container.
Output ISOs land in `dist/`.

### Where things live
| To change… | Edit… |
|---|---|
| Installed packages | `config/package-lists/thakhin.list.chroot` |
| Security tools | `config/hooks/normal/0400-security-tools.hook.chroot` |
| Desktop / theme | `config/includes.chroot/etc/skel/.config/xfce4/…` and `0850`/`0900` hooks |
| Branding art | `container/gen-art.sh` |
| Installer slideshow | `config/includes.chroot/etc/calamares/branding/thakhin/show.qml` |
| Facts / quiz | `config/includes.chroot/usr/local/bin/thakhin-facts` · `tarzan-check` |

## Pull request workflow

1. **Fork** the repo and create a branch: `git checkout -b my-change`.
2. Make your change. Keep it focused; match the surrounding style.
3. **Test locally** — at minimum, confirm the build still completes:
   `./build.sh amd64` (and `arm64` if you touched arch-specific bits).
4. Shell scripts must pass `bash -n`; keep hooks resilient (a missing package must
   not abort the whole build — follow the `|| true` pattern used in existing hooks).
5. Commit with a clear message and open a PR against `main` using the PR template.

## Guidelines

- **Keep hooks non-fatal** where a package/network step might fail (the security
  arsenal is best-effort by design).
- **Burmese first, English alongside** for user-facing strings.
- **Stay on-brand** — the မဘသ / Anti-Tarzan / AnonyLatt voice is part of the project,
  but keep it good-natured satire.
- Don't commit built ISOs (they're git-ignored) or large binaries.

## Code of Conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

အမျိုးကိုစောင့်၊ ဘာသာကိုစောင့်၊ သာသနာကိုစောင့် — Data ကိုလည်းစောင့် ☸
