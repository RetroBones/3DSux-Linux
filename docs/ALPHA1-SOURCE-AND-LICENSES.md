<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# 3DSux Alpha 1 — code licensing and binary/source correspondence

Copyright © 2026 RetroBones (this document and the independently authored 3DSux files expressly identified below).

This release-specific declaration accompanies the Alpha 1 distribution and source archives. It is an explicit file-level license declaration by the project, not a blanket relicensing of upstream code. It supplements the historical review documents inside the archives. The archive files and compiled payloads are not changed by this declaration.

## 1. Release identity

The R094 archives were assembled from the user-confirmed R093.1 installation and verified on the host. The three release assets were uploaded to the Alpha 1 draft and GitHub reported matching SHA-256 digests. These are the exact archives covered by this document.

| Artifact | Bytes | SHA-256 |
| --- | ---: | --- |
| `3DSux-Alpha1.tar.gz` | 143955294 | `e8b67751b137d18a0c93d06e969eecb90b35090f372fd130894f9252c1d69fd3` |
| `3DSux-Alpha1-sources.tar.gz` | 1411679822 | `9347865be124000e870c86ddd931b424e370218607a624fc2e3d65af6222d278` |

Package manifest SHA-256: `2157f4947a13507fcf1c50d5b7512c6a968bb3ebf75fa456a9ad4ef6e266cd77`.

The distribution archive's root is `3DSux-Alpha1/`; the source archive's root is `3DSux-Alpha1-sources/`. All archive-relative paths below omit these leading directory names. The source archive includes the historical baseline plus the final release delta. Use the final delta for changed components, not the historical baseline alone. Matching source is to be offered alongside the binary on the [same release page](https://github.com/RetroBones/3DSux-Linux/releases), without additional charge.

## 2. Explicit license declaration for original 3DSux code

The independently authored 3DSux code listed in this section is licensed under **SPDX-License-Identifier: GPL-3.0-or-later**, with copyright © 2026 RetroBones. You may redistribute and modify it under GNU GPL version 3 or (at your option) any later version. It is provided without warranty, as stated in the license. The full GNU GPL version 3 text is `LICENSE` in both archives and in the [public repository](https://github.com/RetroBones/3DSux-Linux/blob/main/LICENSE).

The following exact path list serves as the file-specific marking; an absent inline SPDX header does not narrow this express grant. Each entry is relative to the distribution root; the identical source file is under `alpha1/distribution/` in the source archive.

```text
install.sh
installer/alpha_tui.py
installer/alpha_tui_ui.py
installer/alpha_package.py
installer/alpha_prepare.py
installer/alpha_write_v2.py
installer/alpha_recovery.py
installer/alpha_cfw.py
installer/alpha_wlan.py
installer/alpha_resume.py
installer/i003_inventory.py
installer/i003_card_mount.py
installer/i003_card_plan.py
installer/i003_card_transfer.py
installer/i003_compat.py
installer/i003_populate.py
installer/i003_boot.py
installer/preflight.py
installer/prepare_i001.py
installer/sd_write.py
installer/wifi_i002.py
installer/3dsux-wlan.gm9
```

The following original project sources are marked GPL-3.0-or-later at the exact paths listed, relative to `alpha1/project/` in the source archive. The license also applies to the project's generated copy of the R093 broker in `alpha1/installed-overlays/etc/sv/3dsux-desktop-input/run`. The R084 mapper is a separate userspace program using Linux UAPI headers; their original terms and applicable syscall exception remain in force.

```text
tools/jwm-input-r084-mapper.c
installer/i003_firstboot_r092.sh
installer/i003_console_run_v2.sh
installer/i003_desktop_launch_v2.sh
installer/i003_desktop_input_run_r093.sh
installer/i003_xorg_input_r084.conf
installer/alpha_network_run_v4.sh
installer/alpha_network_v4_local_test.sh
installer/i003_jwmrc_wifi.xml
installer/wifi_config_launch.sh
installer/i003_void_prompt.sh
installer/i003_jwmrc_en.xml
jwm/jwmrc
```

The following original historical 3DSux build/installer files are also expressly marked GPL-3.0-or-later, relative to `baseline/project-source-review/installer/` in the source archive (and to the same listed names under `baseline/project-source-review/R040/installer/` if a historical counterpart is present):

```text
alpha_package.py
alpha_prepare.py
alpha_write_v2.py
preflight.py
selection.py
sd_write.py
prepare_i001.py
wifi_i002.py
3dsux-wlan.gm9
i003_inventory.py
i003_populate.py
i003_card_plan.py
i003_compat.py
i003_card_transfer.py
i003_boot.py
i003_card_mount.py
i003_initramfs.py
i003_initrd_extent.py
i003_rootfs.py
i003_rootfs_build.sh
i003_configure.py
i003_configure.sh
i003_activate.py
i003_firstboot.sh
i003_console_run.sh
i003_desktop_launch.sh
alpha_network_run.sh
alpha_network_v2.sh
```

This grant applies to independently authored 3DSux material only. It does not purport to grant rights in third-party material. The following exclusions are deliberate:

- `alpha1/project/installer/wifi_config_r079.sh` and `alpha1/project/installer/vendor/wifi-config/wifi-config`: AGPL-3.0-or-later, original Dennis Schulmeister-Zimolong copyright and modification notices preserved. The independent launcher is listed separately above.
- Kernel patches including R093 and R067 remain Linux-derived work under the applicable kernel/file-level terms (GPL-2.0-only where applicable); this declaration is not a GPLv3 relicensing of them.
- FIRM loader, ARM9 firmware, custom fbdev patches, Debian and Void sources, BusyBox, wpa_supplicant, dialog, GCC and its runtime library exceptions, glibc, upstream headers and other third-party files retain their own applicable terms. Original upstream notices prevail.
- Other unlisted files are not newly relicensed by this declaration. The aggregate distribution is multi-licensed.

## 3. Source correspondence by shipped component

The evidence labels distinguish exact payload matches, verified source/configuration inputs and retained upstream build instructions. They do not claim a new build or a legal sign-off. SHA-256 pins below identify the released payloads, not merely earlier development builds.

| Shipped component | Corresponding source and instructions in the source archive | Evidence |
| --- | --- | --- |
| Installer and WLAN extraction script | `alpha1/distribution/`; the explicit file list in section 2; `INSTALLATION.md` and `install.sh`. | R094 exact copies of final shipped source; TUI includes the final stage-15 wording and R093.1 manifest pin. |
| ARM11 kernel `boot/linux/zImage` and DTB | `baseline/sources/SOURCE-MAP.json` custom kernel entry, ordered 29 baseline patches and exact kernel config; `baseline/supplement/BUILDING.md`; `alpha1/project/patches/linux-3ds-circlepad-desktop-navigation-r093.patch`; `BUILDING-ALPHA1.md`. | R046 historical rebuild matched four artifacts; final R093 kernel compiled successfully with the additional navigation patch; R093.1 verified DTB/config unchanged. |
| `ath6kl.ko` (R067) | Same historical kernel base/config/patch series, with `alpha1/project/patches/linux-ar6014-console-log-levels.patch` applied separately. | R067 logging-only module retained; R093.1 Module.symvers and vermagic match. The module was not taken from the older R018 rebuild or rebuilt with R093. |
| ARM9 `boot/linux/arm9linuxfw.bin` | `baseline/sources/arm9/`, upstream source at `206978444c04c65d1fc9e5a841196f7bd1623926` and the SD-write patch; `baseline/supplement/BUILDING.md`. | R051 exact binary match. |
| Luma payload `boot/luma/payloads/3DSux.firm` | `baseline/sources/loader/`, upstream source at `ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0`; `baseline/supplement/BUILDING.md`, section 4 below. | R051 ARM9/ARM11 payload and entrypoint/address match; full FIRM packaging revision not proven. |
| `boot/linux/initramfs.cpio.gz` (static BusyBox + 3DSux init) | `baseline/sources/busybox/debian/busybox/`, `baseline/supplement/busybox/`, `baseline/supplement/busybox/debian/`, `baseline/project-source-review/installer/i003_boot.py`, `i003_initramfs.py`, `i003_initrd_extent.py`; section 5 below. | Exact Debian binary and initramfs generator identified; historical generated BusyBox configuration not independently recovered. |
| Static wpa_supplicant 2.12 | `baseline/sources/wpa/`, mapped Debian cross-runtime sources, config and `baseline/supplement/BUILDING.md`. | R048 exact binary comparison; six exact Debian source groups acquired in R050. |
| Custom Xorg fbdev | `baseline/sources/SOURCE-MAP.json` fbdev entry; source/recipe, ordered two patches, `baseline/supplement/fbdev/`, build notes. | R005 exact historical XBPS/module hash match; both patches apply to upstream 0.5.1; historical complete build environment not reconstructed. |
| R084 userspace pointer/keyboard mapper | `alpha1/project/tools/jwm-input-r084-mapper.c`, `BUILDING-ALPHA1.md`, mapped Debian cross-runtime sources in baseline. | Exact source pin and ARM static binary verified in R084/R085; command below. |
| Desktop/firstboot/network scripts and configs | `alpha1/project/installer/`, generated broker under `alpha1/installed-overlays/`, unchanged baseline build/generator files. | R094 checked final overlay bytes against rootfs members, including R092 firstboot and R093 broker. |
| wifi-config R079 | `alpha1/project/installer/wifi_config_r079.sh`, `wifi_config_launch.sh`, original `vendor/wifi-config/` source and notices. | Exact R079 payload and launcher; AGPL original and modified source. |
| Standalone dialog | `alpha1/dialog/`: source distfile, exact Void recipe and build-support archives, original COPYING. | R094 resolved historical Void revision `62edc5a5dd8a948a4e1608cc9394f81ed07333a6`; source SHA-256 `78b3dd18d95e50f0be8f9b9c1e7cffe28c9bf1cdf20d5b3ef17279c4da35c5b5`. |
| 200 retained XBPS packages | `baseline/sources/SOURCE-MAP.json` maps each exact installed package version to recipe, support snapshot, distfiles and notices. Use the referenced archive paths relative to `baseline/sources/`; `baseline/sources/README.md` explains reconstruction. | 200 packages, 176 historical source recipe groups. Five removed firmware-related packages are excluded. GCC runtime selection is detailed in section 6. |

Final payload SHA-256 identifiers (paths relative to `alpha-candidate/` for boot files; the others are inside rootfs):

| Payload | SHA-256 |
| --- | --- |
| zImage | `f6c32ebaf5a886510cf01ff13daeb80702fcf962c57e6207c82fdab2bb6fa317` |
| DTB | `f76d7ceced19a3c2a835e726db58dcc8b343040629e6f279485c8089876dc322` |
| ARM9 firmware | `cde2e179483d7a9d6a71eb157c3b6798a4ba2bef1b4c5ad9c615a1a3574334da` |
| FIRM loader | `c89877ef88f44c109b661926f801a56cf420f6372a310fba53a4e130b8d582af` |
| initramfs | `27f24ecf686fde463264f9760fd1da732ce64c31e4b6c6f7bc9c0d93c961d6c1` |
| rootfs.tar.gz | `1669b249caf188699a0e1c63bcace55c128b1081b556c76c26582ec73ab80aee` |
| R067 ath6kl | `30baccc9cf51f61d83c197635a06e9573a4baf4b30a490490759b3492506cb9d` |
| R084 mapper | `6d578efea522f59090454b50a960cff59091e16a5bc045b49d5f433a26e1d554` |
| R093 broker | `948444659b3ed29a4ba13d714b7d6130783c62f19f88f36cc7dc71078e3f8b55` |
| dialog | `a7a2130cf6b5809074b500b7ffa82d8f84a84d4f61f7a1279a8a7b1cdb199998` |

The exact R084 compiler invocation was:

```sh
arm-linux-gnueabi-gcc -std=c11 -O2 -Wall -Wextra -Werror \
  -march=armv6k -marm -static jwm-input-r084-mapper.c \
  -o 3dsux-input-mapper-r084
```

The R084 mapper uses the Debian ARM EABI **soft-float** cross toolchain (GCC 12.2.0-14, binutils 2.40); do not confuse its static runtime source with the Void hard-float GCC 14 runtime packages. The R093 broker template substitutes the actual mapper SHA-256 for `@MAPPER_SHA@`. The resulting script is included verbatim.

## 4. FIRM packaging tool provenance

The [exact upstream workflow](https://github.com/linux-3ds/firm_linux_loader/blob/ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0/.github/workflows/build.yml) uses Ubuntu 20.04, GCC ARM None EABI and Binutils, installs [TuxSH/firmtool](https://github.com/TuxSH/firmtool) directly from Git without a version or commit pin, then invokes `make` with `CC=arm-none-eabi-gcc`. The [exact upstream Makefile](https://github.com/linux-3ds/firm_linux_loader/blob/ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0/Makefile) specifies the packaging command:

```sh
make -C arm9 CC=arm-none-eabi-gcc
make -C arm11 CC=arm-none-eabi-gcc
firmtool build firm_linux_loader.firm -D arm9/firm_linux_loader_arm9.elf arm11/firm_linux_loader_arm11.elf -C NDMA XDMA -i
```

The supplied loader source includes its Makefiles and the matching build inputs collected in R051/R052 (Ubuntu newlib 3.3.0-0ubuntu1 and gcc-arm-none-eabi 15:9-2019-q4-0ubuntu1). R051 matched the two loadable payloads. The historical CI did not pin the packaging utility, and the precise firmtool commit used for the shipped FIRM has not been recovered. Do not assign an invented version or claim full-file reproducibility. Use upstream firmtool as the host packaging utility with the documented command; any newly selected tool revision is a reconstruction choice, not historical evidence. No firmtool runtime is included in Alpha 1.

## 5. Static BusyBox configuration and source

The shipped initramfs contains the executable extracted from Debian `busybox-static_1.35.0-4+deb12u1+b1_armel.deb` (binary package SHA-256 `061813bf602fdec8f81f07afd196a0e1b8ab0223fbbe9d7b4e003ee44130a60f`). The extracted BusyBox binary SHA-256 is `98fb02116495550c10073f3b793ca84cdbafb65b1bba0ae3f76f3105f4f85572`. Its source version is **1:1.35.0-4+deb12u1**, not a separately modified 3DSux BusyBox.

The source archive contains the exact Debian source package, Debian packaging/patches, six configuration files from that package, `debian/rules`, control and copyright, and the matching binary buildinfo in `baseline/supplement/busybox/`. Extract the supplied .dsc with `dpkg-source -x` in a fresh Bookworm build workspace, use the Debian packaging rules for the **armel busybox-static** package, with the supplied static fragment `debian/config/pkg/static` and the other fragments selected by the rules. Use the full rules/configuration mechanism rather than treating that one fragment as a complete .config. For example, on a compatible Debian armel build environment, install the declared build dependencies and invoke `dpkg-buildpackage -B -us -uc` from the extracted source tree; use the resulting busybox-static armel package for the project initramfs generator. The supplied `i003_initramfs.py` reproduces the project extraction and clean-initramfs construction from the exact pinned original Debian binary; its original package pin must not be bypassed without intentionally updating and validating a modified build.

The source package control's Built-Using glibc 2.36-9+deb12u14 is supplied. The supplement retains conservative source candidates for GCC 12.2.0-14+deb12u1 and libxcrypt 1:4.4.33-2. The buildinfo checksum identifies the exact Debian binary; its signature was not independently verified. The exact final generated .config and historical compiler environment were not separately recovered. The optional historical linux-libc-dev 6.1.159-1 source could not be acquired; no actual linked contribution from that header package was established. These are evidence limitations, not a statement that the required source is missing or that they are automatically immaterial. Verify the supplied Debian rules and configuration fragments and investigate any concrete source gaps.

Upstream package reference: [Debian BusyBox source](https://sources.debian.org/src/busybox/1%3A1.35.0-4%2Bdeb12u1/) and [Debian busybox-static](https://packages.debian.org/bookworm/busybox-static).

## 6. Void GCC runtime recipe and build choices

The retained XBPS packages `libatomic`, `libgcc`, and `libstdc++` are all version **14.2.1+20250405_4**, mapped to the same recipe group `gcc:13016625a6c`. The [exact historical GCC recipe](https://github.com/void-linux/void-packages/blob/13016625a6c0a4add76d35bedf84b18a8bec6d3a/srcpkgs/gcc/template) was independently inspected; Git blob `544eaa7a6422578b2a1ce0c6cce7403d18b9e9af`. The complete recipe archive, matching Void build-support snapshot and distfile objects are referenced in `baseline/sources/SOURCE-MAP.json`.

- The armv6l/glibc branch uses target `arm-linux-gnueabihf`, ARMv6 with VFP and hard float, enables autolink for libatomic, shared runtimes and POSIX threads, disables multilib, uses GNU linker hashes, and enables GNU unique objects. Preserve the full recipe rather than using this abbreviated list as a replacement.
- `libgcc_package`, `libatomic_package` and `libstdc++_package` select the respective shared libraries from that GCC build. The libgcc/libstdc++ package hooks explicitly install the GCC Runtime Library Exception text. Preserve file-level terms and exception text for all applicable runtimes; the upstream source includes their own licensing information.
- The snapshot and five distfile checksums (GCC 14-20250405, GMP 6.3.0, MPFR 4.2.1, MPC 1.3.1, ISL 0.26) are in the recipe and source map. The optional external GNAT bootstrap downloads are selected only for i686/x86_64 in this recipe; they are not armv6l distfiles.
- The recipe declares options `ada`, `gnatboot`, `bindist`, `gccbin` and a default Ada option. The historical package builder's actual selected options and native/cross/bootstrap mode have not been independently recovered from a build log; do not claim the defaults were necessarily the actual choices. The source recipe retains all option branches and patches.

To reconstruct the Void packages, unpack the matching build-support and recipe archives into a clean Void packaging tree, supply the checksum-pinned distfiles under the filenames in the source map, follow that revision's xbps-src bootstrap procedure, then build for `armv6l` using `./xbps-src -a armv6l pkg gcc` with a suitable build environment. The full recipe and its subpackage functions control the build/install operations; the abbreviated options above are not an independently proven historical configure command. Preserve the actual upstream copyrights, GPL/LGPL texts and runtime exceptions.

## 7. Scope and remaining evidence limits

The GPL requires the actual corresponding source and applicable scripts/information for compilation and installation, not a guarantee of byte-identical reproduction. See the [GNU GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html#MustSourceBuildToMatchExactHashOfBinary). Lack of exact historical compiler timestamps or a host tool version alone is not proof of missing corresponding source; conversely, the absence of a bit-for-bit requirement does not excuse a missing relevant modification, build script, or runtime source.

The final source bundle supersedes the older R059-only scope through the R094 delta; older internal review labels are retained as historical evidence, not the current licensing declaration. This document does not certify complete transitive license compliance. Actual archive contents, nested source/notice scope and any concrete missing corresponding-source inputs must be checked before public release. The source archive and this declaration must remain accessible alongside the binary. No proprietary console material is intended for distribution.
