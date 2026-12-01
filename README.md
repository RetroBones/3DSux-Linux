<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright 2026 RetroBones (this README only) -->

# 3DSux-Linux

**Native Void Linux for the New Nintendo 3DS XL (RED-001)**

[![Ko-fi](https://img.shields.io/badge/Support%20me%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/retrobones)

> **Pre-beta / private publication staging repository.** No public release or installable beta is available here yet. Content is undergoing technical, legal and license review. **Do not flash development artifacts to a console.**

3DSux is an experimental native GNU/Linux port for Nintendo's **New Nintendo 3DS XL (RED-001)**, using a modified Nintendo 3DS Linux kernel and a **Void Linux armv6l / glibc** userspace. Linux runs on the console's ARM11 processors; it is **not an emulator**.

The goal is a usable, independently bootable Linux system with working storage, Wi-Fi, terminal and graphical desktop, and ultimately native acceleration via a PICA200 Mesa/Gallium driver.

## Verified development milestones

The separate [3DSux development repository](https://github.com/RetroBones/3DSux) documents physical RED-001 test results for:

- persistent Void Linux on an ext4 SD partition, **runit** and **XBPS**;
- four ARM11 CPU cores (bounded SMP testing);
- SD read/write through the ARM9/PXI bridge;
- Atheros AR6014 Wi-Fi, WPA2, DHCP/IP and SSH;
- Xorg/fbdev with a lightweight **JWM** desktop and XTerm;
- input from Circle Pad, C-Stick, D-pad and selected buttons;
- a separate Buildroot rescue environment.

**These are development milestones, not a promise that a distributable image has passed beta acceptance.** Some Wi-Fi configurations and longer-running system behaviors still require validation. Other hardware features (including audio and cameras) are not claimed to be supported.

## Graphics

**PICA200 Mesa/Gallium: work in progress; not yet a general-purpose GPU driver.** Several narrowly scoped hardware tests and Mesa CPU-side integrations have been completed, but reusable GPU memory lifetime, safe submission and end-to-end OpenGL/GLX rendering are **not** currently established for the public beta. No release is planned until the relevant safety and acceptance criteria are met.

## Hardware compatibility

Current physical validation target: **New Nintendo 3DS XL (RED-001)**. The common device-tree file `nintendo3ds_ktr.dtb` covers the New 3DS family; this does **not** mean that KTR-001 or Old 3DS devices have been physically tested by 3DSux.

## Boot chain and homebrew ecosystem

The tested development setup uses **boot9strap** and **Luma3DS** as part of its firmware/payload boot chain, with a modified [firm_linux_loader](https://github.com/linux-3ds/firm_linux_loader) FIRM payload. [GodMode9](https://github.com/d0k3/GodMode9) is useful for maintenance/recovery but is **not** a runtime requirement of the Linux userspace. The Homebrew Launcher is **not** a prerequisite for native Void Linux.

Sources and community resources: [boot9strap](https://github.com/SciresM/boot9strap), [Luma3DS](https://github.com/LumaTeam/Luma3DS), [3dbrew](https://www.3dbrew.org/wiki/Main_Page), and [3DS Hacks Guide](https://3ds.hacks.guide/). These tools and communities remain independent of 3DSux.

## Core software and origins

| Layer | Basis / role |
| --- | --- |
| Linux kernel/BSP | [linux-3ds/linux](https://github.com/linux-3ds/linux), [niazlv/linux](https://github.com/niazlv/linux) |
| ARM9 service firmware | [linux-3ds/arm9linuxfw](https://github.com/linux-3ds/arm9linuxfw) |
| Linux FIRM loader | [linux-3ds/firm_linux_loader](https://github.com/linux-3ds/firm_linux_loader) |
| Userland | [Void Linux](https://voidlinux.org/) armv6l, glibc, runit, XBPS |
| Desktop | Xorg, fbdev, JWM, XTerm |
| Remote access | OpenSSH (Void); Dropbear (Buildroot recovery) |
| GPU stack | [Mesa 3D](https://www.mesa3d.org/) 26.2.3 + experimental PICA200 Gallium code |
| Recovery | [Buildroot](https://buildroot.org/) |

See [upstream pins](docs/UPSTREAMS.md), [dependencies](docs/DEPENDENCIES.md), [third-party notices](THIRD_PARTY_NOTICES.md), and [file-by-file license audit](docs/LICENSE_AUDIT.md).

**Note for reviewers:** the linked `RetroBones/3DSux` development repository is currently **private**. These links do not yet satisfy public-release source-code obligations. Release-specific code and patches must be made accessible to the recipients under their applicable licenses before any GPL-covered binary distribution.

## Releases and installation

There are **no installation instructions or release images in this repository yet**. Public beta publication will require reproducible source/build manifests, complete binary/source-license compliance, safe installation and recovery documentation, and verified hardware tests. See [review checklist](docs/RELEASE_CHECKLIST.md).

## Licensing, commercial use and source availability

3DSux is intended to support commercial installation, modification, sharing and redistribution **under each component's applicable license**. The repository is a collection of independently licensed components, **not** a single work that can all be relicensed under GPLv3.

For new, independently authored 3DSux materials specifically marked as such, the intended default is **GPL-3.0-or-later**; the supplied `LICENSE` contains that license. This does **not** override GPLv2 kernel/ARM9 obligations, Mesa/PICA200 files currently marked MIT, or other third-party terms. An explicit per-file SPDX identifier or upstream notice takes precedence. The existing PICA200 MIT license does not guarantee copyleft for downstream modifications.

Redistributors of GPL-covered binaries must provide corresponding source to recipients as their applicable GPL terms require. GPL does **not** necessarily require public worldwide GitHub publication of every privately made change. Commercial installers are welcome; source identification and build provenance are strongly encouraged, and an enforceable provenance requirement remains subject to legal review.

**No proprietary Nintendo firmware, NAND images, encryption keys, console secrets or extracted wireless firmware are included.**

## Credit and independence

Project: [RetroBones](https://github.com/RetroBones). Thanks to the maintainers and contributors of every project listed above. Nintendo and related marks belong to their owners. 3DSux is an independent homebrew/Linux project and is **not affiliated with or endorsed by Nintendo, Void Linux or upstream maintainers**.

This staging README will be updated to reflect the **actual** first beta build, its exact components and verified scope.
