<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Dependencies and roles (Alpha 1)

Copyright © 2026 RetroBones (this document).

**Do not use this as a sufficient build manifest.** The [package and license inventory](ALPHA1_PACKAGE_LICENSES.md) lists all 200 retained XBPS packages. See the [published source archive](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz) and [release-specific source correspondence](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) for build information and evidence limits.

| Type | Component | Necessary for |
| --- | --- | --- |
| Target operating system | Void Linux armv6l (glibc), runit, XBPS | Native persistent system |
| Kernel | Patched linux-3ds / niazlv kernel & KTR/RED device tree | Native ARM11 Linux and peripheral interfaces |
| ARM9 service | Patched arm9linuxfw | SD/PXI hardware service used by system |
| Bootloader | Patched firm_linux_loader FIRM payload | Launch Linux |
| Reference console boot setup | boot9strap, Luma3DS | Previously tested payload loading chain |
| Network | Modified ath6kl / AR6014 firmware; static wpa_supplicant 2.12; WPA2/DHCP | Wi-Fi connectivity; proprietary firmware must be obtained locally |
| Wi-Fi configuration | Adapted wifi-config (R079), standalone dialog 1.3.20260107_1 | Local WPA2 configuration via terminal/JWM |
| Early userspace | Debian BusyBox static armel 1:1.35.0-4+deb12u1+b1 | Initramfs utilities |
| Desktop | Xorg + patched fbdev, JWM, XTerm | Framebuffer GUI |
| Void SSH | OpenSSH | Remote access demonstrated in development; SSH disabled in Alpha 1 |
| Recovery SSH | Dropbear | Buildroot rescue |
| Recovery environment | Buildroot | Separate development maintenance/recovery environment; not part of the current Alpha 1 source archive |
| Experimental GPU | Mesa 26.2.3; PICA200 Gallium source | Development only; excluded from Alpha 1 |
| Maintenance tool | GodMode9 | Optional; not used by Linux userspace |
| Community reference | 3dbrew, 3DS Hacks Guide | Research / preparation documentation, not runtime dependency |

**Not a required Linux runtime dependency:** Homebrew Launcher, devkitPro/libctru, GodMode9. They may be used in other console workflows or to build specific homebrew components; none should be called a mandatory runtime dependency without evidence.

**Known host tools appearing in development scripts:** Git, Bash, Python 3, Podman, Debian container, GNU make, ARM cross-compilers, Meson/Ninja, and TuxSH firmtool (depending on which component is built). Host tool versions and full prerequisites must be pinned and verified per published release build.

## Mandatory release manifests

1. Full XBPS package list: name, version, architecture, installed files where appropriate, package license.
2. All software built outside XBPS: exact source revision, compile/link flags, applied patches, toolchain, source license.
3. BusyBox initramfs and its applicable source/license manifest; Buildroot package manifest and licenses if a separate recovery image is distributed.
4. Boot chain and firmware provenance, excluding non-redistributable blobs.
5. Per-artifact SHA-256, verified from packaged contents.
6. Corresponding Source and license-notice bundle.

Source material: `RetroBones/3DSux` README, `docs/UPSTREAMS.md`, `BASE_VOID_ROADMAP.md`, and build scripts on `feature/pica200-mesa-driver`.
