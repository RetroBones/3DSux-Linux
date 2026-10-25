<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Upstream source baselines

Copyright © 2026 RetroBones (this document).

These are **observed development pins**, not yet a first-beta exact source manifest. Copies of the upstream sources are **not included** in this staging repository.

| Component | Source | Revision / archive | Role |
| --- | --- | --- | --- |
| Kernel BSP | https://github.com/linux-3ds/linux | `7071ec29fd3ebd55d00a70cb6482e98d4702c5f2` | Original Nintendo 3DS Linux platform |
| Kernel hardware bring-up | https://github.com/niazlv/linux/tree/nintendo3ds-hw | `2b783be325df346a515f47b2b3f04cdc766de8f5f` | SDIO / AR6014 and hardware support |
| FIRM Linux loader | https://github.com/linux-3ds/firm_linux_loader | `ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0` | Linux payload launch |
| ARM9 Linux firmware | https://github.com/linux-3ds/arm9linuxfw | `206978444c04c65d1fc9e5a841196f7bd1623926` | PXI/SDMMC bridge |
| Mesa 3D | https://archive.mesa3d.org/mesa-26.2.3.tar.xz | Version `26.2.3`; SHA256 `1628058a8d2c0615975de5a15ab7bbb9638c50000b5bed9456ff423ea034a81f` | Gallium/NIR development |
| Dropbear | https://github.com/mkj/dropbear | `DROPBEAR_2026.94` | Buildroot/early recovery SSH |
| TuxSH firmtool | https://github.com/TuxSH/firmtool | `fdc7085c2394d87ce5dbdfecdf51423e1e7b00a1` | Loader build tooling |

Source: development repo `docs/UPSTREAMS.md`, inspected 2026-10-25. Each upstream update must be consciously versioned; do not replace fixed IDs with floating branch names in a reproducible release.

**Additional final-release inputs still to pin:** Void package repository snapshot/installed package list, libcs/toolchains, Xorg/JWM build recipes, all kernel and Mesa patch sequences, Luma/boot9strap installation prerequisites and exact firmware-free release contents. These are not yet established by this staging repository.

Related community references: [boot9strap](https://github.com/SciresM/boot9strap), [Luma3DS](https://github.com/LumaTeam/Luma3DS), [GodMode9](https://github.com/d0k3/GodMode9), [3dbrew](https://www.3dbrew.org/wiki/Main_Page) and [3DS Hacks Guide](https://3ds.hacks.guide/).

The externally sourced Atheros AR6014 Nintendo firmware is **not included** in any upstream pin/public artifact here.
