<!-- Public organization profile (repository ReNavi-ps2/.github, file profile/README.md). Publish at release. -->

<p align="center">
  <img src="https://raw.githubusercontent.com/ReNavi-ps2/.github/main/profile/logo.png" alt="ReNavi" width="160">
</p>

<h1 align="center">ReNavi</h1>

<p align="center">
  <b>PlayStation®BB Navigator, brought back to life on every PlayStation 2 — fat and slim.</b><br>
  Open-source navigator, maintained Linux kernel, multilingual interface, restored online channels.
</p>

<p align="center">
  <a href="https://github.com/ReNavi-ps2/renavi/releases/latest"><b>Download</b></a> ·
  <a href="https://github.com/ReNavi-ps2/renavi#installation">Install guide</a> ·
  <a href="https://github.com/ReNavi-ps2/renavi/discussions">Community</a> ·
  <a href="#support-the-project">Support</a> ·
  <a href="https://github.com/ReNavi-ps2/support/blob/main/HALL_OF_FAME.md">Hall of Fame</a>
</p>

---

### What is ReNavi?

ReNavi (by AKuHAK) is my reworking of the PlayStation®BB Navigator (PSBBN), the Japanese-only
online menu Sony shipped for the PS2 HDD in 2002–2008, inspired by PSBBN Definitive and PSBBN Nexus.

- **Runs on slim consoles** as well as fat ones, from an internal HDD, USB or MMCE.
- **Open navigator.** `bn` is built from source ([open-bn](https://github.com/ReNavi-ps2/open-bn), heavily tweaked), so bugs are fixed in code, not with binary patches.
- **Maintained Linux 2.4 kernel:** 48-bit LBA (large drives), exFAT, MBR partitions next to APA, MMCE SD cards, safe power-off.
- **Multilingual**, switchable from the system settings, with more languages to come.
- **Much faster:** online channels load significantly faster, offline channels open almost instantly.
- **Online again:** HTTPS through a local proxy, restored channels, own system updates.
- **New channels**, such as the PKG Catalog and the Hall of Fame.

### Repositories

| Repository | What it is |
|---|---|
| [renavi](https://github.com/ReNavi-ps2/renavi) | Releases, installer, documentation, issue tracker |
| [open-bn](https://github.com/ReNavi-ps2/open-bn) | The navigator (`bn`) and its system scripts, built from source |
| [psbbn-kernel](https://github.com/ReNavi-ps2/psbbn-kernel) | PS2 Linux 2.4.17 kernel (GPL-2.0) |
| [updates](https://github.com/ReNavi-ps2/updates) | System update server (GitHub Pages) |
| [pkg-catalog](https://github.com/ReNavi-ps2/pkg-catalog) | PKG Catalog channel: homebrew packages (GitHub Pages) |
| [support](https://github.com/ReNavi-ps2/support) | Support page and Hall of Fame list (GitHub Pages) |

### Support the project

ReNavi is free and will stay free. Donations pay for test consoles, drives and capture
hardware, and for the time it takes to keep everything working.

- 💖 **GitHub Sponsors:** [github.com/sponsors/AKuHAK](https://github.com/sponsors/AKuHAK)
- ☕ **Ko-fi:** [ko-fi.com/akuhak](https://ko-fi.com/akuhak)
- ▶️ **YouTube:** [@AKuHAK1](https://www.youtube.com/@AKuHAK1): release videos and development notes
<!-- second donation platform: add here when the account exists (see FUNDING.yml) -->

Supporters who agree to be listed get their name on the
**[Hall of Fame](https://github.com/ReNavi-ps2/support/blob/main/HALL_OF_FAME.md)**,
both here and in the Hall of Fame channel on the console.

### Credits

ReNavi stands on the work of many people: Sony Computer Entertainment (the original navigator
and the PS2 Linux kernel), Matteo Turri and CosmicScale (open-bn), CosmicScale (art database, PSBBN Definitive translations), dnunez (PSBBN Nexus, MMCE boot), Mega Man (jur) (ps2fs,
slim Ethernet, NFS root), Andrew Church, Rick Gaiser (Neutrino), pcm720 (OSDMenu), the MMCE developers, the ps2dev and
ps2homebrew communities, and the translators of the language packs. The full list is in
[THIRD_PARTY.md](https://github.com/ReNavi-ps2/renavi/blob/main/THIRD_PARTY.md).

<sub>ReNavi is a fan project. It is not affiliated with, endorsed or sponsored by Sony Interactive
Entertainment. “PlayStation” and “PlayStation BB Navigator” are trademarks of Sony Interactive
Entertainment Inc. No Sony software or content is distributed in these repositories.</sub>
