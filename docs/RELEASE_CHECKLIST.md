<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# First public release — review gates

Copyright © 2026 RetroBones (this document).

**Publishing documentation is distinct from releasing installable software.** The first candidate is Alpha 1. The source review archive and package inventory have been assembled and host-checked; the following outstanding gates remain applicable before binary publication. Do not change visibility or publish binaries without explicit owner approval.

## Documentation-only preview

- [ ] Review the public-facing README, teaser link and feature claims.
- [ ] Inspect all tracked files, Git history and available repository assets for private or non-redistributable material before changing visibility.
- [ ] Confirm that the preview contains no installation images or misleading download claims.
- [ ] Obtain explicit owner approval for the visibility change.

## Installable Alpha 1

All applicable gates below must pass before distributing the beta, even if the documentation-only preview is already public.

- [ ] Obtain independent technical review of this staging README and factual feature claims.
- [ ] Review [LICENSE_AUDIT.md](LICENSE_AUDIT.md), GPLv2-only/GPLv3 compatibility, exact corresponding source and third-party notice scope. Existing GPL-3.0-or-later policy for independently authored, explicitly marked materials is retained.
- [ ] Preserve upstream licenses and file-specific notices; confirm licensing scope of newly exported independent code.
- [ ] Confirm the exact final RED-001 kernel/loader/ARM9/rootfs artifacts and SHA-256 values against the host-checked candidate, then physically test the final candidate without promoting host PASS to hardware PASS.
- [ ] Verify Alpha 1 excludes the experimental PICA200 accelerated driver. GPU submission and MIT driver provenance gates remain applicable to a later GPU-enabled release, not Alpha 1.
- [ ] Build the release image reproducibly from known versions with a firmware-free redistributable component set.
- [x] Assemble host-checked candidate package/source inventory and private source review archive (200 packages, 1,104 archive files).
- [ ] Finalize the matching source/build scripts, transitive license scope, and complete required license/attribution notices as delivered to users.
- [ ] Include release-matching modified wifi-config source, local launcher/integration, original copyright and AGPL notices, and matching dialog source/recipe and LGPL notices in the delivered source/notice bundle; verify both additions outside the 200-package XBPS inventory.
- [ ] **Export release-corresponding code, patches and scripts from the PRIVATE development repo** to a source location that satisfies every distributed component's license; private GitHub links alone are insufficient for public binary recipients.
- [ ] Check for Nintendo firmware, NAND, wireless firmware, encryption keys, Wi-Fi credentials, SSH private keys, local captures, device IDs, proprietary disassembly and other private material.
- [ ] Complete safe installation, boot configuration, backups, rollback, recovery and known-limitations documentation.
- [ ] Verify known-good Nintendo original boot and 3DSux/Linux fallback on actual RED-001 after candidate installation.
- [ ] Add usable build/source provenance metadata to released images (`/etc/3dsux-release` or analogous), with accurate modification and distributor information.
- [ ] Check binary artifacts, third-party notices and required source-distribution methods **as delivered to users**.
- [ ] Tag a signed/checksummed versioned beta release and distribute it only when all applicable beta gates pass.

No guarantee is claimed for Old 3DS or New 3DS non-XL variants without their own tests.

A commercial installer may charge for services; the enforceable obligation to provide recipients with source and rights is determined by **each component's actual license**. Global publication of all private modifications is **not** an existing GPL obligation.
