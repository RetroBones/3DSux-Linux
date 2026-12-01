<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright 2026 RetroBones (this README only) -->

<h1 align="center">COMING SOON!</h1>

<h2 align="center">3DSux-Linux</h2>

<p align="center"><strong>Native Void Linux on the New Nintendo 3DS XL</strong></p>

<p align="center">
  <a href="https://youtu.be/V6cufwLho88"><img alt="Watch the teaser on YouTube" src="https://img.shields.io/badge/Watch%20the%20teaser-YouTube-FF0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white"></a>
  <a href="https://ko-fi.com/retrobones"><img alt="Support 3DSux on Ko-fi" src="https://img.shields.io/badge/Support%20me%20on%20Ko--fi-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white"></a>
</p>

3DSux is an experimental project bringing a native GNU/Linux desktop to Nintendo's handheld console. It runs **Void Linux directly on the New Nintendo 3DS XL's ARM11 hardware** — no emulator, no remote desktop.

This is the official release repository for 3DSux. The first public beta is in development.

## First look

[**Watch the first 3DSux teaser on YouTube**](https://youtu.be/V6cufwLho88)

The video shows the JWM desktop and Fastfetch running on a real New Nintendo 3DS XL. It is a preview of the development system, not footage of a finished beta or a demonstration of hardware-accelerated graphics.

## What's working so far?

The following milestones have been demonstrated during development on physical New Nintendo 3DS XL hardware (RED-001):

| Feature | Development status |
| --- | --- |
| Native Linux | Void Linux (armv6l, glibc), runit and XBPS |
| CPU | Four ARM11 cores demonstrated in bounded SMP tests |
| Storage | Persistent ext4 SD-card filesystem; SD read/write via ARM9/PXI |
| Networking | Wi-Fi (WPA2), DHCP and SSH demonstrated; some configurations still need validation |
| Desktop | Xorg, framebuffer graphics, JWM and XTerm |
| Controls | Circle Pad, C-Stick, D-pad and selected buttons |
| Recovery | Separate Buildroot rescue environment |
| GPU acceleration | Experimental PICA200 Mesa/Gallium driver in development |

These are development milestones, not a finalized compatibility or release feature list.

## The PICA200 GPU

One of the main goals is native hardware acceleration through Mesa/Gallium. Narrow hardware tests and CPU-side driver integration have already been completed. Safe GPU submission, memory ownership and reuse, and end-to-end accelerated OpenGL/GLX rendering still need to be established.

The desktop shown in the teaser uses framebuffer graphics. A working desktop does not mean the GPU driver is finished.

## Hardware compatibility

Development and physical testing currently target the **New Nintendo 3DS XL (RED-001)**. Other New Nintendo 3DS models and the original Nintendo 3DS family have not been validated by this project. Audio and cameras are not claimed to be supported.

The tested boot setup uses boot9strap and Luma3DS with a modified Linux FIRM loader. GodMode9 is optional for maintenance and recovery; the Homebrew Launcher is not a Linux runtime requirement.

## Download and installation

**No public beta, downloadable installation image or final installation instructions are available yet.** There is no announced release date.

When the beta is ready, this repository will provide versioned downloads, supported hardware information, installation and recovery instructions, checksums, and the required source and license information.

- [GitHub Releases](https://github.com/RetroBones/3DSux-Linux/releases) — future official downloads.
- [Installation status](docs/INSTALL.md) — prerequisites and current limitations.

Please do not install raw development images or diagnostic builds as a substitute for the beta.

## Stay updated

If you want to follow the project, star this repository or use **Watch → Custom → Releases** on GitHub to receive release notifications once it is public.

If you enjoy unusual Linux ports and want to support the work, you can [buy me a coffee on Ko-fi](https://ko-fi.com/retrobones). Donations are entirely optional and do not purchase early access.

## Built on open-source software

3DSux builds on the work of many independent projects:

| Component | Upstream project |
| --- | --- |
| Linux kernel and 3DS hardware support | [linux-3ds/linux](https://github.com/linux-3ds/linux), [niazlv/linux](https://github.com/niazlv/linux) |
| ARM9 service firmware | [arm9linuxfw](https://github.com/linux-3ds/arm9linuxfw) |
| Linux boot payload | [firm_linux_loader](https://github.com/linux-3ds/firm_linux_loader) |
| Userspace | [Void Linux](https://voidlinux.org/) |
| Desktop | [X.Org](https://www.x.org/), [JWM](https://joewing.net/projects/jwm/), XTerm |
| Graphics research | [Mesa](https://www.mesa3d.org/) |
| Recovery environment | [Buildroot](https://buildroot.org/) |
| Boot and maintenance | [boot9strap](https://github.com/SciresM/boot9strap), [Luma3DS](https://github.com/LumaTeam/Luma3DS), [GodMode9](https://github.com/d0k3/GodMode9) |

Special thanks to the Nintendo 3DS homebrew community, [3dbrew](https://www.3dbrew.org/wiki/Main_Page) and the [3DS Hacks Guide](https://3ds.hacks.guide/) community.

For more technical background, see the [upstream baselines](docs/UPSTREAMS.md), [dependency inventory](docs/DEPENDENCIES.md) and [release checklist](docs/RELEASE_CHECKLIST.md). Development takes place separately; the exact release source manifest will be provided with the beta.

## Licensing

3DSux is a collection of independently licensed components. The [repository license](LICENSE) applies to explicitly marked, independently authored GPL-3.0-or-later materials; it does not replace the licenses of upstream software. Commercial use, modification and redistribution are permitted according to each component's applicable terms.

See [third-party notices](THIRD_PARTY_NOTICES.md) and the [preliminary license audit](docs/LICENSE_AUDIT.md). Release-specific source, notices and build information must be available to recipients as required by the applicable licenses.

No proprietary Nintendo firmware, NAND images, encryption keys, console secrets or extracted wireless firmware are included in this repository.

---

Developed by [RetroBones](https://github.com/RetroBones).

3DSux is an independent homebrew/Linux project and is not affiliated with or endorsed by Nintendo, Void Linux or other upstream projects. Nintendo and related trademarks belong to their respective owners.
