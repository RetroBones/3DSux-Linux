<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Third-party acknowledgements and license notices

**Alpha 1 — updated 2026-12-07.** Credits and license information for the released distribution. The matching source archive and [release-specific declaration](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) are available alongside the binary on the [Alpha 1 release page](https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1). Historical evidence limitations remain documented. Copyright © 2026 RetroBones for this document only.

The 3DSux-Linux distribution is assembled from multiple separately copyrighted projects. **No single license applies automatically to the whole distribution.** Where third-party source or binaries are shipped, retain their actual copyright notices, SPDX identifiers and complete applicable license texts; this summary is not a replacement.

| Project | Upstream | Known license scope | Relationship |
| --- | --- | --- | --- |
| Linux kernel / 3DS BSP | https://github.com/linux-3ds/linux | Kernel GPL-2.0-only; Linux-syscall-note applies to relevant UAPI headers, individual file terms may differ | Modifications and platform integration |
| niazlv Nintendo 3DS kernel fork | https://github.com/niazlv/linux/tree/nintendo3ds-hw | Inherited Linux kernel license/file notices | AR6014/SDIO hardware basis |
| FIRM Linux loader | https://github.com/linux-3ds/firm_linux_loader | GPL-2.0-or-later as stated in original README | Linux boot component; both section payloads reproduced from pinned upstream |
| FatFs R0.12 (ChaN) | https://elm-chan.org/fsw/ff/ | Original permissive notice in vendored source; preserve exact file-level terms | Loader filesystem support |
| ARM9 Linux firmware | https://github.com/linux-3ds/arm9linuxfw | GPLv2 as stated in README; no confirmed 'or later' permission | Patched ARM9 service firmware |
| Mesa / Gallium | https://www.mesa3d.org/ | Predominantly MIT; individual components/files differ | Source framework; pinned Mesa 26.2.3 |
| 3DSux PICA200 driver source | Private development source (release export pending) | **MIT** (12 inspected files) | Experimental local driver; not included in Alpha 1 |
| Void Linux | https://voidlinux.org/ | Per-package licenses | ARMv6 userspace |
| runit, XBPS, glibc | Their individual projects | Per-package licenses | Void userspace |
| X.Org, fbdev, JWM, XTerm | Their individual projects | Per-component licenses; custom fbdev 0.5.1 MIT | Desktop stack |
| BusyBox | https://busybox.net/ | GPL-2.0-only, with applicable third-party/runtime notices | Debian static armel early userspace binary |
| wpa_supplicant | https://w1.fi/wpa_supplicant/ | BSD terms and applicable linked library terms | Custom static 2.12 build |
| wifi-config | https://github.com/DennisSchulmeister/wifi-config | AGPL-3.0-or-later | Modified local WPA2 configuration frontend (R079) |
| dialog | https://invisible-island.net/dialog/ | LGPL-2.1-only (Void recipe declaration; preserve actual file-level terms) | Standalone Void armv6l executable used by wifi-config |
| GNU GCC, Binutils, glibc | https://www.gnu.org/ | GPL/LGPL and applicable runtime exceptions, file-level terms | Build toolchains and linked runtimes |
| Newlib | https://sourceware.org/newlib/ | Multiple permissive and other file-level licenses | FIRM loader runtime |
| libxcrypt | https://github.com/besser82/libxcrypt | Applicable upstream and Debian file-level notices | Conservative BusyBox runtime source candidate; linkage not established |
| Debian and Ubuntu | https://www.debian.org/ and https://ubuntu.com/ | Per-package source and packaging licenses | Distribution packages and historical build environments |
| Void package recipes and infrastructure | https://github.com/void-linux/void-packages | Preserve repository COPYING and individual recipe/file notices | Historical recipes and shared build support |
| OpenSSH / Dropbear | Their individual projects | Per-component licenses | Remote access / rescue |
| Buildroot | https://buildroot.org/ | Multiple licenses | Rescue and build framework |
| TuxSH firmtool | https://github.com/TuxSH/firmtool | Preserve upstream host-tool notices; historical packaging revision unverified | Build tool, not a Linux runtime component |
| boot9strap | https://github.com/SciresM/boot9strap | Refer to upstream notices | Existing console boot chain |
| Luma3DS | https://github.com/LumaTeam/Luma3DS | Refer to upstream notices | Existing console boot chain |
| GodMode9 | https://github.com/d0k3/GodMode9 | Refer to upstream notices | Optional maintenance utility, not runtime dependency |

The Homebrew Launcher and general 3DS homebrew libraries have **not** been asserted as mandatory dependencies. 3dbrew and 3DS Hacks Guide are useful documentation references, not linked software libraries.

## Additional credits and attribution

3DSux gratefully acknowledges the original authors and contributors of the Nintendo 3DS Linux ports, the Void Linux project and package maintainers, the GNU Project, Debian and Ubuntu package maintainers, the X.Org community, and the developers of all included utilities and libraries. Thanks also to the 3DS homebrew community, 3dbrew and the 3DS Hacks Guide maintainers. These acknowledgements do not imply endorsement.

The following credits are drawn from the actual candidate notice review. They supplement, rather than replace, the original copyright notices and license texts:

- **wifi-config:** Copyright (C) 2023 Dennis Schulmeister-Zimolong. Modified in 2026 for 3DSux; preserve the original notices, modification notices, full AGPL text and exact modified source. [Pinned upstream source](https://github.com/DennisSchulmeister/wifi-config/tree/042c637d9ba058b1031a0d57f5657901a5300f4f).
- **dialog:** Thanks to Thomas E. Dickey and the original dialog contributors. Preserve the actual copyright and license notices of the included `dialog-1.3.20260107_1.armv6l` binary and its matching source and Void packaging.
- **FatFs:** Copyright (C) 2016, ChaN. The pinned loader includes FatFs R0.12; see the [original source notice](https://github.com/linux-3ds/firm_linux_loader/blob/ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0/arm9/source/fatfs/ff.c).
- **FreeType:** This software is based in part on the work of the FreeType Team. Copyright 1996-2002, 2006 by David Turner, Robert Wilhelm, and Werner Lemberg. [FreeType Project](https://freetype.org/).
- **Independent JPEG Group:** This software is based in part on the work of the Independent JPEG Group. Thanks also to the libjpeg-turbo contributors.
- **Cyrus SASL:** This product includes software developed by Computing Services at Carnegie Mellon University (http://www.cmu.edu/computing/).
- **LibTIFF:** Copyright © 1988-1997 Sam Leffler; Copyright © 1991-1997 Silicon Graphics, Inc. The included LZW implementation incorporates software developed by the University of California, Berkeley, with contributions from James A. Woods, Spencer Thomas and Joseph Orost.
- **OpenLDAP:** Credit to the OpenLDAP Project, OpenLDAP Foundation, University of Michigan at Ann Arbor, and the other original contributors. Preserve the actual OpenLDAP license revisions and copyright notices applicable to included files.
- **DejaVu fonts:** Bitstream Vera Fonts copyright (c) 2003 Bitstream, Inc.; imported Arev glyphs copyright (c) 2006 Tavmjong Bah. DejaVu changes are public domain. Preserve the complete font license, naming conditions and applicable additional notices.
- **Berkeley DB:** Credit to Oracle and its affiliates, the Regents of the University of California, Harvard University and other original contributors. The actual DB license includes source-access conditions for accompanying software that uses DB; do not rely on the package's BSD-4-Clause metadata label alone.
- **bzip2:** Copyright (C) 1996-2019 Julian R Seward.
- **ICU:** Credit to Unicode, Inc., IBM and the ICU data/software contributors; preserve the full Unicode and third-party notice collection.
- **libglvnd:** Credit to NVIDIA Corporation and X.Org contributors; retain the exact upstream copyright and permission notices and identify any changes.
- **libpng:** Credit to the PNG Reference Library authors and contributors; preserve original notices and distinguish modified sources.
- **Nettle:** Preserve its GPLv2, GPLv3 and LGPLv3 texts and applicable file-level terms; all three top-level COPYING files have been identified.
- **Void artwork, configuration and data:** Credit to Void Linux, IANA, the tz database contributors, and the void-runit authors. Preserve recipe COPYING context and applicable asset/data-specific terms; a package metadata public-domain declaration does not override other notices.

See the [200-package candidate inventory](docs/ALPHA1_PACKAGE_LICENSES.md) for all package versions and declared licenses.

## License texts supplied here

- [GNU GPL version 3](LICENSE) — intended default for explicitly marked, independently owned 3DSux materials, **not** a blanket license for the system.
- [GNU GPL version 2](LICENSES/GPL-2.0-only.txt) — reference for the GPLv2 kernel and ARM9 components.
- [MIT](LICENSES/MIT.txt) — reference for the PICA200 driver and MIT-licensed upstream components.
- [GNU AGPL version 3](LICENSES/AGPL-3.0.txt) — wifi-config (version 3 or later).
- [GNU LGPL version 2.1](LICENSES/LGPL-2.1-only.txt) — dialog (Void recipe declaration).

## Redistribution condition

A host-verified candidate inventory and a private source review archive now exist. Before publishing the combined image, complete the source-scope and notice review, preserve all applicable license texts and modification notices, and provide matching corresponding source and relevant build/installation scripts with the distributed binaries. Provide installation information where GPLv3 requires it. For online distribution, offer equivalent access to matching source alongside the binaries, without additional charge. The MIT license itself does not oblige downstream modifiers to publish source. The notices on this page are not the complete release notice bundle.

No Nintendo firmware, keys, NAND dumps, proprietary extracted Wi-Fi firmware or console-specific data may be added to this repo.

See [license audit](docs/LICENSE_AUDIT.md) for direct evidence and remaining blockers.
