<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Third-party acknowledgements and license notices

**Staging document — pending release-specific manifest.** Copyright © 2026 RetroBones for this document only.

The 3DSux-Linux distribution is assembled from multiple separately copyrighted projects. **No single license applies automatically to the whole distribution.** Where third-party source or binaries are shipped, retain their actual copyright notices, SPDX identifiers and complete applicable license texts; this summary is not a replacement.

| Project | Upstream | Known license scope | Relationship |
| --- | --- | --- | --- |
| Linux kernel / 3DS BSP | https://github.com/linux-3ds/linux | Kernel generally GPL-2.0-only WITH Linux-syscall-note for applicable headers; individual files may differ | Modifications and platform integration |
| niazlv Nintendo 3DS kernel fork | https://github.com/niazlv/linux/tree/nintendo3ds-hw | Inherited Linux kernel license/file notices | AR6014/SDIO hardware basis |
| FIRM Linux loader | https://github.com/linux-3ds/firm_linux_loader | GPL-2.0-or-later as stated in original README | Patched boot component |
| ARM9 Linux firmware | https://github.com/linux-3ds/arm9linuxfw | GPLv2 as stated in README; no confirmed 'or later' permission | Patched ARM9 service firmware |
| Mesa / Gallium | https://www.mesa3d.org/ | Predominantly MIT; individual components/files differ | Source framework; pinned Mesa 26.2.3 |
| 3DSux PICA200 driver source | https://github.com/RetroBones/3DSux/tree/feature/pica200-mesa-driver/mesa/pica200 | **MIT** (12 inspected files) | Experimental local driver; not yet imported |
| Void Linux | https://voidlinux.org/ | Per-package licenses | ARMv6 userspace |
| runit, XBPS, glibc | Their individual projects | Per-package licenses | Void userspace |
| X.Org, fbdev, JWM, XTerm | Their individual projects | Per-component licenses | Desktop stack |
| OpenSSH / Dropbear | Their individual projects | Per-component licenses | Remote access / rescue |
| Buildroot | https://buildroot.org/ | Multiple licenses | Rescue and build framework |
| boot9strap | https://github.com/SciresM/boot9strap | Refer to upstream notices | Existing console boot chain |
| Luma3DS | https://github.com/LumaTeam/Luma3DS | Refer to upstream notices | Existing console boot chain |
| GodMode9 | https://github.com/d0k3/GodMode9 | Refer to upstream notices | Optional maintenance utility, not runtime dependency |

The Homebrew Launcher and general 3DS homebrew libraries have **not** been asserted as mandatory dependencies. 3dbrew and 3DS Hacks Guide are useful documentation references, not linked software libraries.

## License texts supplied here

- [GNU GPL version 3](LICENSE) — intended default for explicitly marked, independently owned 3DSux materials, **not** a blanket license for the system.
- [GNU GPL version 2](LICENSES/GPL-2.0-only.txt) — reference for the GPLv2 kernel and ARM9 components.
- [MIT](LICENSES/MIT.txt) — reference for the PICA200 driver and MIT-licensed upstream components.

## Redistribution condition

Before publishing a combined image, produce a **complete installed-package manifest**, identify **every source and license**, retain notices, and deliver the appropriate corresponding source/build instructions for copyleft-covered binaries. The MIT license itself does **not** oblige downstream modifiers to publish source.

No Nintendo firmware, keys, NAND dumps, proprietary extracted Wi-Fi firmware or console-specific data may be added to this repo.

See [license audit](docs/LICENSE_AUDIT.md) for direct evidence and remaining blockers.
