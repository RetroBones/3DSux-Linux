<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright 2026 RetroBones (this README only) -->

<h1 align="center">3DSux-Linux</h1>

<p align="center"><strong>Alpha 1 — available now</strong></p>

<p align="center"><strong>Native Void Linux • Built-in Wi-Fi • XBPS Package Management</strong></p>
<p align="center">On the New Nintendo 3DS XL</p>

<p align="center">
  <img src="assets/3DSux-screenshot.png" alt="3DSux running Void Linux with JWM and Fastfetch on a New Nintendo 3DS XL" width="600">
</p>
<p align="center"><em>Native Void Linux with JWM and Fastfetch, captured on real hardware.</em></p>

<p align="center">
  <a href="https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1"><img alt="Download Alpha 1" src="https://img.shields.io/badge/Download-Alpha%201-238636?style=for-the-badge&amp;logo=github"></a>
  <a href="https://youtu.be/V6cufwLho88"><img alt="Watch the teaser on YouTube" src="https://img.shields.io/badge/Watch%20the%20teaser-YouTube-FF0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white"></a>
  <a href="https://ko-fi.com/retrobones"><img alt="Support 3DSux on Ko-fi" src="https://img.shields.io/badge/Support%20me%20on%20Ko--fi-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white"></a>
</p>

3DSux is an experimental project bringing a native GNU/Linux desktop to Nintendo's handheld console. It runs **Void Linux directly on the New Nintendo 3DS XL's ARM11 hardware** — no emulator, no remote desktop.

This is the official release repository for 3DSux. The first public release, [Alpha 1](https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1), is available now as an experimental pre-release.

## Key features

The focus of 3DSux is a usable Linux system, not just getting a kernel to boot. Two of its most important achievements are bringing the console's own wireless hardware online and running a persistent, network-connected Void Linux installation with its native package manager.

### Built-in Wi-Fi — Atheros AR6014G-AL1C

The New Nintendo 3DS XL's internal **Atheros AR6014G-AL1C** wireless chip works under Linux using a modified `ath6kl` driver and the SDIO interface. Development has demonstrated firmware loading, WPA2 association, DHCP/IPv4, DNS, bidirectional TCP traffic and authenticated SSH on real hardware. Networking has also been demonstrated with all four ARM11 cores online.

No external Wi-Fi adapter or host-computer network bridge is needed for this tested connection. The required proprietary wireless firmware is obtained locally from the owner's console material and is not distributed with the project. Some Wi-Fi configurations and long-running stability still need validation.

### A real Void Linux installation — XBPS

Rather than being limited to a fixed, minimal demo root filesystem, 3DSux runs **Void Linux armv6l/glibc** as a persistent operating system on an ext4 SD-card partition, with **runit** as its init system and **XBPS** as its native package manager.

DNS, HTTPS and XBPS repository synchronization have been verified during development, including the native Void boot path. This provides a foundation for installing and managing compatible ARMv6 packages through the standard Void package-management tools (`xbps-install`, `xbps-query`, `xbps-remove`), without rebuilding an entire Linux image for each application. Package availability and application compatibility depend on the ARMv6 architecture and hardware limitations.

The teaser above shows the development desktop on real hardware, using framebuffer graphics rather than hardware-accelerated rendering.

## Features and current status

The following milestones have been demonstrated during development on physical New Nintendo 3DS XL hardware (RED-001):

| Feature | Development status |
| --- | --- |
| **Void Linux / XBPS** | Persistent native armv6l/glibc userspace, runit and verified XBPS repository synchronization |
| CPU | Four ARM11 cores demonstrated in bounded SMP tests |
| Storage | Persistent ext4 SD-card filesystem; SD read/write via ARM9/PXI |
| **Built-in Wi-Fi** | Atheros AR6014G-AL1C, modified ath6kl/SDIO, WPA2, DHCP, DNS and SSH demonstrated |
| Desktop | Xorg, framebuffer graphics, JWM and XTerm |
| Controls | Circle Pad, C-Stick, D-pad and selected buttons |
| Recovery | Separate Buildroot rescue environment used during development |
| GPU acceleration | Experimental PICA200 Mesa/Gallium driver; not included in Alpha 1 |

Alpha 1 includes the persistent Void Linux system, framebuffer desktop, local input controls and optional Wi-Fi configuration. The table also records development milestones, not guarantees on every device. SSH is disabled in Alpha 1; the separate development rescue environment is not shipped.

## The PICA200 GPU

Native PICA200 acceleration through Mesa/Gallium is a separate development goal. **Alpha 1 uses framebuffer graphics and does not include the experimental accelerated GPU driver.** Hardware-accelerated OpenGL/GLX rendering is not yet supported by 3DSux.

## Hardware compatibility

Physical testing has been performed only on a **European New Nintendo 3DS XL (RED-001)**. No region-specific restriction is expected, but other regions and hardware models have not been tested. See the [disclaimer](#disclaimer) below for details. Audio and camera support are not claimed.

The tested boot setup uses boot9strap and Luma3DS with a modified Linux FIRM loader. GodMode9 is optional for maintenance and recovery; the Homebrew Launcher is not a Linux runtime requirement.

## Download and installation

**[Read the complete installation guide](docs/INSTALL.md) before installing.** Alpha 1 is available as a public pre-release. A Linux computer, a separate SD card (8 GB minimum, 16 GB or larger recommended) and a console with boot9strap are required.

| Download | Purpose | Size |
| --- | --- | ---: |
| [**3DSux-Alpha1.tar.gz**](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1.tar.gz) | Linux distribution and installer | 144 MB |
| [3DSux-Alpha1-sources.tar.gz](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz) | Matching source code and build information | 1.41 GB |
| [ALPHA1-SOURCE-AND-LICENSES.md](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) | License declaration and source correspondence | |
| [SHA256SUMS](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/SHA256SUMS) | SHA-256 checksums | |

Download the distribution and checksum file into the same directory on your Linux computer. Read the accompanying source and license declaration. The source archive is not required for installation.

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

Only proceed if the downloaded distribution reports `OK` in the checksum check. Then extract and run the installer as a regular user:

```sh
tar -xzf 3DSux-Alpha1.tar.gz
cd 3DSux-Alpha1
sh install.sh
```

The installer will repartition the selected SD card after confirmation; preserve your original card. See the [installation guide](docs/INSTALL.md) for all prerequisites and numbered steps. Do not download GitHub's automatically generated source-code ZIP or tarball as the installation package.

[Release page and all assets](https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1) · [All releases](https://github.com/RetroBones/3DSux-Linux/releases)

## Stay updated

If you want to follow the project, star this repository or use **Watch → Custom → Releases** on GitHub to receive notifications about future releases.

If you enjoy unusual Linux ports and want to support the work, you can [buy me a coffee on Ko-fi](https://ko-fi.com/retrobones). Donations are entirely optional and do not purchase early access.

## Built on open-source software

3DSux builds on the work of many independent projects:

| Component | Upstream project |
| --- | --- |
| Linux kernel and 3DS hardware support | [linux-3ds/linux](https://github.com/linux-3ds/linux), [niazlv/linux](https://github.com/niazlv/linux) |
| ARM9 service firmware | [arm9linuxfw](https://github.com/linux-3ds/arm9linuxfw) |
| Linux boot payload | [firm_linux_loader](https://github.com/linux-3ds/firm_linux_loader), ChaN's [FatFs](https://elm-chan.org/fsw/ff/) |
| Userspace and packages | [Void Linux](https://voidlinux.org/), [XBPS](https://github.com/void-linux/xbps), runit |
| Desktop | [X.Org](https://www.x.org/), [xf86-video-fbdev](https://gitlab.freedesktop.org/xorg/driver/xf86-video-fbdev), [JWM](https://joewing.net/projects/jwm/), XTerm |
| Early userspace and Wi-Fi authentication | [BusyBox](https://busybox.net/), [wpa_supplicant](https://w1.fi/wpa_supplicant/) |
| Wi-Fi configuration | [wifi-config](https://github.com/DennisSchulmeister/wifi-config) by Dennis Schulmeister-Zimolong (adapted for 3DSux), [dialog](https://invisible-island.net/dialog/) |
| Build and runtime libraries | [GNU Project](https://www.gnu.org/), [Newlib](https://sourceware.org/newlib/), [Debian](https://www.debian.org/), [Ubuntu](https://ubuntu.com/), [libxcrypt](https://github.com/besser82/libxcrypt) |
| Fonts and image libraries | [DejaVu Fonts](https://dejavu-fonts.github.io/), [FreeType](https://freetype.org/), [libjpeg-turbo](https://libjpeg-turbo.org/), libpng, LibTIFF |
| Graphics research (not included as an accelerated driver in Alpha 1) | [Mesa](https://www.mesa3d.org/) |
| Recovery environment | [Buildroot](https://buildroot.org/) |
| Boot and maintenance | [boot9strap](https://github.com/SciresM/boot9strap), [Luma3DS](https://github.com/LumaTeam/Luma3DS), [GodMode9](https://github.com/d0k3/GodMode9) |

Special thanks to the Nintendo 3DS homebrew community, [3dbrew](https://www.3dbrew.org/wiki/Main_Page) and the [3DS Hacks Guide](https://3ds.hacks.guide/) community.

For technical background, see the [upstream baselines](docs/UPSTREAMS.md), [dependency inventory](docs/DEPENDENCIES.md) and [Alpha 1 package and license inventory](docs/ALPHA1_PACKAGE_LICENSES.md). Development takes place separately.

## Licensing

3DSux is a collection of independently licensed components. The [repository license](LICENSE) applies to explicitly marked, independently authored GPL-3.0-or-later materials, including the exact file list in the [Alpha 1 code licensing and source correspondence declaration](docs/ALPHA1-SOURCE-AND-LICENSES.md); it does not replace the licenses of upstream software. Commercial use, modification and redistribution are permitted according to each component's applicable terms.

See [third-party credits and notices](THIRD_PARTY_NOTICES.md), the [Alpha 1 package license inventory](docs/ALPHA1_PACKAGE_LICENSES.md) and the [license audit](docs/LICENSE_AUDIT.md). The GPL-3.0-or-later policy is retained for explicitly marked independent 3DSux materials; Linux kernel derivatives and other upstream components retain their applicable terms. The experimental PICA200 driver is not part of Alpha 1. Release-specific source, notices and build information must be available to recipients as required by the applicable licenses. The matching R094 source archive and R095 release-specific license/source correspondence declaration are published alongside the distribution; see the download links above for exact identity, build guidance and remaining evidence limits.

No proprietary Nintendo firmware, NAND images, encryption keys, console secrets or extracted wireless firmware are included in this repository.

---

Developed by [RetroBones](https://github.com/RetroBones).

3DSux is an independent homebrew/Linux project and is not affiliated with or endorsed by Nintendo, Void Linux or other upstream projects. Nintendo and related trademarks belong to their respective owners.

## Disclaimer

**Hardware and region compatibility.** 3DSux has been tested only on a European New Nintendo 3DS XL (RED-001). There is no known reason for 3DSux itself to be region-locked, but compatibility with consoles from other regions has not been verified. Users may also try 3DSux on other Nintendo 3DS family models at their own risk; these models have not been tested, and no guarantee of successful installation, booting or functionality is given. Use the boot setup appropriate to your console model and region.

**Use at your own risk.** 3DSux is experimental software provided "as is", without warranty of any kind. To the fullest extent permitted by applicable law, the developer and contributors accept no liability for any damage, hardware or software malfunction, bricking, data loss, loss of functionality or other consequences arising from the installation, use or attempted use of 3DSux or its associated tools and instructions. Users are responsible for backing up their data before proceeding.

## Security notice

**Legacy software.** Due to hardware compatibility requirements, 3DSux uses outdated software components, including a legacy Linux kernel, which may contain known or undiscovered security vulnerabilities and may no longer receive upstream security updates. Security patches, ongoing maintenance and protection against security threats are not guaranteed. Users are responsible for assessing these risks, securing their devices and networks, applying available updates, and exercising appropriate caution when installing software, handling sensitive data or connecting the device to untrusted networks or the Internet. 3DSux is not recommended for security-critical use. To the fullest extent permitted by applicable law, the developer and contributors accept no liability for security breaches, unauthorized access, data compromise or other security-related damage arising from the use of 3DSux.
