<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# 3DSux-Linux license audit — Alpha 1

Copyright © 2026 RetroBones (this document).

**Last updated:** 2026-12-07  
**Evidence:** Alpha 1 installer/source review, plus historical GPU-branch inspection.  
**Status:** Preliminary source-review only. **NOT a legal sign-off**, complete transitive license inventory, or release authorization.

## Final Alpha 1 release correspondence — 2026-12-07

The R094 distribution and source archives were staged and both uploaded archive digests match the accepted host report. The release-specific [code licensing and binary/source correspondence declaration](ALPHA1-SOURCE-AND-LICENSES.md) explicitly marks the original installer, mapper and listed project sources GPL-3.0-or-later, identifies each final shipped component, records the unpinned historical firmtool invocation, Debian BusyBox packaging/configuration inputs, and the exact Void GCC runtime recipe/ARMv6 hard-float choices. The earlier baseline review below is historical; the final R094 source delta and source mapping are controlling for changed components. Physical installation has been user-confirmed. Remaining evidence limitations are stated in the declaration, not silently closed. Alpha 1 was published on 2026-12-07 (EET). All four public release asset digests were checked against the accepted R094/R095 results. See the [published companion](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) including the R095 archive-readback evidence, and the [matching source archive](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz). Publication does not establish comprehensive legal clearance.

## Alpha 1 candidate evidence — 2026-12-06

The project retains **GPL-3.0-or-later** for explicitly marked, independently authored 3DSux materials. This is the existing policy, not a conversion of inherited code or of the aggregate operating system. Kernel-derived code remains subject to GPL-2.0-only and applicable file-level terms; the ARM9 firmware and loader retain their original upstream licensing. Existing MIT PICA200 driver notices remain unchanged; that driver is outside Alpha 1.

| Component or evidence | Current review result |
| --- | --- |
| Void root filesystem | 200 retained packages mapped to 176 historical source recipe groups; see [package inventory](ALPHA1_PACKAGE_LICENSES.md) |
| Kernel, device tree and ath6kl | Exact rebuild comparison matched vmlinux, zImage, DTB and ath6kl.ko; 29 ordered patches and exact config collected |
| ARM9 firmware | Exact binary comparison matched; source and patch collected |
| FIRM loader | Both ARM9/ARM11 payloads matched; whole FIRM packaging and historical firmtool pin not proven |
| Custom fbdev | Historical package and module hashes matched; both patches apply to original 0.5.1 source; exact recipe/support collected |
| Static wpa_supplicant 2.12 | Exact binary comparison matched; six Debian source groups collected, link-map and startup-object evidence reviewed |
| BusyBox | Exact Debian source version and package checksum matched; buildinfo checksum matches accepted binary, signature not independently verified; glibc and conservative GCC/libxcrypt source candidates acquired |
| Source archive | 1,104 files, 1,420,236,800 bytes; member-by-member SHA-256 readback passed, including 28 tracked installer/build source files |
| Notice review | 101 original rootfs notice files, 326 source notice candidates, 25 focused evidence files in source archive; 19 focused packages reviewed for notice terms |

The optional historical Linux header source version used during BusyBox's build was unavailable through the signed source indexes; no linked contribution has been established. The exact buildinfo and source-candidate evidence must not be interpreted as proof of all linked code. Preserve the actual upstream terms and any applicable runtime exceptions.

**Historical review requirements and continuing evidence limits:** review complete corresponding-source/generator scope, actual license texts and attribution in the delivered artifacts, nested source archives and excluded private/proprietary material; verify installation and physical acceptance of the final candidate. The existing public documentation license does not itself establish a license grant for every unmarked source file. Do not mix GPL-2.0-only and GPL-3.0-only code into a combined derivative without compatible permission. Independent components may coexist in the distribution. No new GPU driver, proprietary console WLAN firmware, recovery image or secrets are being published by this documentation update.

The original R063 source-review archive was private. Its material and the final release delta are delivered in the published R094 source archive; the R095 companion records the final file and source-map checks. This is not a legal sign-off. See [third-party notices](../THIRD_PARTY_NOTICES.md) and the [release checklist](RELEASE_CHECKLIST.md).

## R085 Wi-Fi configuration additions — 2026-12-06

- **wifi-config:** [Upstream](https://github.com/DennisSchulmeister/wifi-config) at `042c637d9ba058b1031a0d57f5657901a5300f4f`; original script, README and AGPL license preserved in the development repository and checked against the pinned upstream. Copyright (C) 2023 Dennis Schulmeister-Zimolong; modified 2026 for 3DSux, with AGPL-3.0-or-later SPDX and modification notice in R079. The R085 candidate installs the R079 source as `/usr/local/lib/3dsux/wifi-config-root` and a local launcher as `/usr/local/bin/wifi-config`. R082 is a separate development revision, not the R085 payload. Supply the actual release-matching script, launcher/integration source and full original license and notices.
- **dialog:** R085 includes a standalone executable from signed Void `dialog-1.3.20260107_1.armv6l.xbps`; SHA-256 `a7a2130cf6b5809074b500b7ffa82d8f84a84d4f61f7a1279a8a7b1cdb199998`. The [Void recipe](https://github.com/void-linux/void-packages/blob/master/srcpkgs/dialog/template) declares LGPL-2.1-only. Retain the exact source revision and recipe from saved package metadata, original notices and applicable library terms. R094 acquired the exact recipe revision `62edc5a5dd8a948a4e1608cc9394f81ed07333a6`, checksum-matched source distfile and original COPYING; the source archive is published.
- These additions are separate from the previously reviewed 200 XBPS packages and private 1,104-file source archive. The existing component licensing policy is unchanged. Release-specific source and notice material for these additions is included in the published R094 archive. See the R095 companion for scope and evidence limits.

## Historical source review (2026-10-25)

### A. FIRM Linux loader

- Upstream: https://github.com/linux-3ds/firm_linux_loader
- Pinned upstream revision: `ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0`
- Root file: `license.txt` = full **GNU GPL version 2** legal text.
- Upstream `README.md` explicitly says **GPLv2 or any later GPL revision** (SPDX shorthand: `GPL-2.0-or-later` for upstream project-level permission).
- Verified production-relevant patch: `patches/firm-linux-loader-irq-mask-v1.patch` modifies **`arm9/source/start.S`**. Upstream `start.S` has no file-level SPDX header; the upstream project-level notice applies unless deeper imported code differs.
- Also identified development/diagnostic patch targets: `arm9/source/main.c`, `arm9/source/draw.c`, `arm9/source/i2c.c`, `arm9/include/i2c.h`, `arm9/source/fatfs/sdmmc.c`, `arm9/source/fatfs/diskio.c`, `arm11/source/start.S`, `common/linux_config.h` and newly generated diagnostic source files. **These historical patches are not necessarily part of the actual release.**
- **Review gate:** enumerate the actual applied loader patches and compiled source set; inspect embedded FatFs/other borrowed files and their separate attribution and license notices.

### B. ARM9 Linux firmware (`arm9linuxfw`)

- Upstream: https://github.com/linux-3ds/arm9linuxfw
- Pinned upstream revision: `206978444c04c65d1fc9e5a841196f7bd1623926`
- Root `LICENSE.txt`: full **GNU GPL version 2**.
- Root `README.md`: **"GPLv2"**, without an explicit `or later` grant.
- Consequently treat it as **GPLv2-only for safe downstream planning**, pending further original-header/rights-holder verification; do **not** substitute GPLv3 for the inherited firmware.
- Verified `patches/arm9linuxfw-sd-write.patch` modifies `source/vdev/sdcard.c`.
- Identified H23 **candidate** patches modify `source/hw/irq.c` and `source/virt/manager.c`; these candidates are **not** automatically in the release baseline.
- Upstream `source/vdev/sdcard.c`, `source/hw/irq.c` and `source/virt/manager.c` contain no file-level SPDX header in inspected content.
- **Review gate:** resolve file-level credits/third-party inclusions across **all** compiled ARM9 files, identify the exact applied patch set and preserve GPLv2 source/notice obligations.

### C. Mesa / PICA200 source

- Upstream: https://www.mesa3d.org/
- Pinned source tarball: `mesa-26.2.3.tar.xz`
- SHA-256 as recorded in development repo: `1628058a8d2c0615975de5a15ab7bbb9638c50000b5bed9456ff423ea034a81f`
- Mesa's own license documentation states that the core and Gallium code are **generally MIT** and instructs reviewers to check individual SPDX identifiers. GLX, generated headers and other portions may use other licenses.
- Inspected **every entry** in development repo `mesa/pica200/`: all **12/12** currently state `SPDX-License-Identifier: MIT`.

| Tracked development file | SPDX |
| --- | --- |
| `mesa/pica200/meson.build` | MIT |
| `mesa/pica200/pica200_context.c` | MIT |
| `mesa/pica200/pica200_drm_descriptor.c` | MIT |
| `mesa/pica200/pica200_fence.c` | MIT |
| `mesa/pica200/pica200_gallium.h` | MIT |
| `mesa/pica200/pica200_h34_validate.h` | MIT |
| `mesa/pica200/pica200_m010_completion_contract.h` | MIT |
| `mesa/pica200/pica200_nir.c` | MIT |
| `mesa/pica200/pica200_nir.h` | MIT |
| `mesa/pica200/pica200_resource.c` | MIT |
| `mesa/pica200/pica200_screen.c` | MIT |
| `mesa/pica200/pica200_winsys.c` | MIT |

- Example: the active host integration maps `mesa/pica200` C sources into `src/gallium/drivers/pica200/` of a local Mesa worktree; those generated/modified worktrees are **not tracked** in the release repo at present.
- **Crucial:** Existing MIT PICA200 sources allow proprietary downstream derivatives; this is **inconsistent with the desired mandatory copyleft on redistributed modifications**. GPLv3 does not retrospectively revoke MIT rights previously granted. A copyright/compatibility review and intentional forward licensing decision is **required before importing the driver**.
- **Review gate:** audit every changed file outside `mesa/pica200/` in the eventual generated Mesa source tree (Gallium target registration, headers, GLX/loader code, tools), and provide complete origin/license attribution.

### D. Linux kernel

Linux kernel-wide terms are **GPL-2.0-only**; the Linux-syscall-note exception applies to relevant UAPI headers and a large file-level license inventory. Do not attempt to relicense kernel-derived patches, `drm` code or vendor-origin sources to GPLv3 by adding a repository-wide LICENSE.

### E. Rights and compliance

1. **Commercial use is permitted** by the major FLOSS license families represented here, subject to compliance.
2. Copyleft source obligations generally follow **distribution** of relevant binaries; private modifications are not automatically public.
3. A business selling installations is not necessarily obliged to push source to GitHub for the entire world; customers must receive the rights and corresponding-source access required by each applicable license.
4. Preserve accurate project attribution and patch provenance; proposed mandatory display of install-source metadata must be separately assessed for license compatibility, legal enforceability and whether it is a runtime feature vs a contractual term.
5. A combined Void image is **multi-licensed**, with package-level notices. `LICENSE` applies only where explicitly stated, not automatically to upstream components.

## Historical review questions (apply only to components in the intended release)

- Exact build and source manifests for **release image**, not merely historical test scripts.
- Full compiled source and binary dependencies including FatFs, firmware/boot-chain tools, userspace packages, Mesa's transitive linked dependencies and any generated headers.
- For a future GPU-enabled release, true authorship of PICA200 MIT driver and legal ability to add future GPL terms.
- Existing GPLv2-only / GPLv3 code combinations, including any direct derivative or single linked work; separate executable files generally need their own analyses.
- Third-party license texts, copyright and modification notices required in actual distributed artifacts.
- Corresponding source / build recipes / scripts for GPL-covered binaries, plus installation information where GPLv3 requires it.
- Reproducible build IDs and honest installation-origin metadata; audit any claim that metadata is legally compulsory.

### Primary upstream evidence

- https://github.com/linux-3ds/firm_linux_loader/blob/ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0/README.md
- https://github.com/linux-3ds/firm_linux_loader/blob/ecb0f0d5a8d8aaafaf5edca279098b52ecfa71a0/license.txt
- https://github.com/linux-3ds/arm9linuxfw/blob/206978444c04c65d1fc9e5a841196f7bd1623926/README.md
- https://github.com/linux-3ds/arm9linuxfw/blob/206978444c04c65d1fc9e5a841196f7bd1623926/LICENSE.txt
- https://docs.mesa3d.org/license.html
- Private development evidence: `RetroBones/3DSux`, branch `feature/pica200-mesa-driver`, path `mesa/pica200/` (authorized access required; not a public source-distribution link).
- https://www.gnu.org/licenses/gpl-faq.en.html
