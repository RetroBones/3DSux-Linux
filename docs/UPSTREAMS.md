<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Upstream source baselines

Copyright © 2026 RetroBones (this document).

These are **observed development pins and selected Alpha 1 source baselines**, not a complete release source manifest. Upstream sources and release-specific build inputs are delivered in the [Alpha 1 source archive](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz), not stored directly in the Git repository. See the [release-specific correspondence](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md).

| Component | Source | Revision / archive | Role |
| --- | --- | --- | --- |
| Kernel BSP | https://github.com/linux-3ds/linux | `7071ec29fd3ebd55d00a70cb6482e98d4702c5f2` | Original Nintendo 3DS Linux platform |
| Kernel hardware bring-up | https://github.com/niazlv/linux/tree/nintendo3ds-hw | `2b783be325df346a515f47b2b3f04cdc766de8f5` | SDIO / AR6014 and hardware support |
| FIRM Linux loader | https://github.com/linux-3ds/firm_linux_loader | `ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0` | Linux payload launch |
| ARM9 Linux firmware | https://github.com/linux-3ds/arm9linuxfw | `206978444c04c65d1fc9e5a841196f7bd1623926` | PXI/SDMMC bridge |
| X.Org fbdev | https://gitlab.freedesktop.org/xorg/driver/xf86-video-fbdev | 0.5.1; Void recipe revision 3 based on commit `822b09df424e9d833638de7c9f6d9e7cfaee6ad2` plus two local patches | Framebuffer desktop |
| wpa_supplicant | https://w1.fi/releases/ | 2.12 | Static Wi-Fi authentication |
| BusyBox | https://busybox.net/ | Debian source 1:1.35.0-4+deb12u1; binary +b1 | Initramfs |
| Newlib | https://sourceware.org/newlib/ | Ubuntu source 3.3.0-0ubuntu1 | FIRM loader runtime |
| Mesa 3D | https://archive.mesa3d.org/mesa-26.2.3.tar.xz | Version `26.2.3`; SHA256 `1628058a8d2c0615975de5a15ab7bbb9638c50000b5bed9456ff423ea034a81f` | Gallium/NIR development only; excluded from Alpha 1 |
| Dropbear | https://github.com/mkj/dropbear | `DROPBEAR_2026.94` | Buildroot/early recovery SSH |
| TuxSH firmtool | https://github.com/TuxSH/firmtool | `fdc7085c2394d87ce5dbdfecdf51423e1e7b00a1` | Development tool pin only; historical Alpha 1 FIRM packaging revision not proven |

Source: development repo `docs/UPSTREAMS.md`, inspected 2026-10-25. Each upstream update must be consciously versioned; do not replace fixed IDs with floating branch names in a reproducible release.

**Alpha 1 status (2026-12-07):** the 200-package [inventory](ALPHA1_PACKAGE_LICENSES.md), 176 historical Void recipe groups, kernel patch sequence/configuration and separately built component sources are mapped in the published R094 archive. The R095 companion documents the final delta and remaining historical build-provenance limits. The kernel baseline above corrects the former invalid 41-character pin. Mesa GPU patch sequences are for a later release.

Related community references: [boot9strap](https://github.com/SciresM/boot9strap), [Luma3DS](https://github.com/LumaTeam/Luma3DS), [GodMode9](https://github.com/d0k3/GodMode9), [3dbrew](https://www.3dbrew.org/wiki/Main_Page) and [3DS Hacks Guide](https://3ds.hacks.guide/).

The externally sourced Atheros AR6014 Nintendo firmware is **not included** in any upstream pin/public artifact here.
