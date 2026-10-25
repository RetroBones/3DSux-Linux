<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Dependencies and roles (pre-beta inventory)

Copyright © 2026 RetroBones (this document).

**Do not use this as a sufficient build manifest.** The authoritative package/version list must be generated from the actual first-beta root filesystem, kernel/build inputs and compiled images.

| Type | Component | Necessary for |
| --- | --- | --- |
| Target operating system | Void Linux armv6l (glibc), runit, XBPS | Native persistent system |
| Kernel | Patched linux-3ds / niazlv kernel & KTR/RED device tree | Native ARM11 Linux and peripheral interfaces |
| ARM9 service | Patched arm9linuxfw | SD/PXI hardware service used by system |
| Bootloader | Patched firm_linux_loader FIRM payload | Launch Linux |
| Reference console boot setup | boot9strap, Luma3DS | Previously tested payload loading chain |
| Network | Modified ath6kl / AR6014 firmware; WPA2/DHCP | Wi-Fi connectivity; proprietary firmware must be obtained locally |
| Desktop | Xorg + patched fbdev, JWM, XTerm | Framebuffer GUI |
| Void SSH | OpenSSH | Remote access |
| Recovery SSH | Dropbear | Buildroot rescue |
| Recovery environment | Buildroot | Maintenance and recovery |
| Experimental GPU | Mesa 26.2.3; PICA200 Gallium source | Development only; no public GPU feature claim yet |
| Maintenance tool | GodMode9 | Optional; not used by Linux userspace |
| Community reference | 3dbrew, 3DS Hacks Guide | Research / preparation documentation, not runtime dependency |

**Not a required Linux runtime dependency:** Homebrew Launcher, devkitPro/libctru, GodMode9. They may be used in other console workflows or to build specific homebrew components; none should be called a mandatory runtime dependency without evidence.

**Known host tools appearing in development scripts:** Git, Bash, Python 3, Podman, Debian container, GNU make, ARM cross-compilers, Meson/Ninja, and TuxSH firmtool (depending on which component is built). Host tool versions and full prerequisites must be pinned and verified per published release build.

## Mandatory first-beta manifests

1. Full XBPS package list: name, version, architecture, installed files where appropriate, package license.
2. All software built outside XBPS: exact source revision, compile/link flags, applied patches, toolchain, source license.
3. Buildroot initramfs package manifest and licenses.
4. Boot chain and firmware provenance, excluding non-redistributable blobs.
5. Per-artifact SHA-256, verified from packaged contents.
6. Corresponding Source and license-notice bundle.

Source material: `RetroBones/3DSux` README, `docs/UPSTREAMS.md`, `BASE_VOID_ROADMAP.md`, and build scripts on `feature/pica200-mesa-driver`.
