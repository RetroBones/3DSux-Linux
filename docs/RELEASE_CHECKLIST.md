<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# First public beta — review gates

Copyright © 2026 RetroBones (this document).

**Everything below is a gate, not a statement that it has been completed.** The GitHub repository must stay **PRIVATE** until its owner explicitly authorizes publication.

- [ ] Obtain independent technical review of this staging README and factual feature claims.
- [ ] Obtain independent legal/license review of [LICENSE_AUDIT.md](LICENSE_AUDIT.md), including GPLv2-only/ GPLv3 compatibility and PICA200 MIT provenance.
- [ ] Decide driver licensing prospectively with confirmed ownership; do not silently rewrite upstream or old MIT notice history.
- [ ] Select the exact tested RED-001 kernel/loader/ARM9/Mesa/recovery/rootfs commits and SHA-256 values.
- [ ] Resolve the GPU memory lifetime and submission safety gate and physically test the beta candidate, without promoting host PASS to hardware PASS.
- [ ] Build the release image reproducibly from known versions with a firmware-free redistributable component set.
- [ ] Produce installed XBPS manifest, transitive source and license inventory, corresponding sources/build scripts, and required complete license/attribution notices.
- [ ] **Export release-corresponding code, patches and scripts from the PRIVATE development repo** to a source location that satisfies every distributed component's license; private GitHub links alone are insufficient for public binary recipients.
- [ ] Check for Nintendo firmware, NAND, wireless firmware, encryption keys, Wi-Fi credentials, SSH private keys, local captures, device IDs, proprietary disassembly and other private material.
- [ ] Complete safe installation, boot configuration, backups, rollback, recovery and known-limitations documentation.
- [ ] Verify known-good Nintendo original boot and 3DSux/Linux fallback on actual RED-001 after candidate installation.
- [ ] Add usable build/source provenance metadata to released images (`/etc/3dsux-release` or analogous), with accurate modification and distributor information.
- [ ] Check binary artifacts, third-party notices and required source-distribution methods **as delivered to users**.
- [ ] Tag a signed/checksummed versioned beta release and publish only when all gates pass.

No guarantee is claimed for Old 3DS or New 3DS non-XL variants without their own tests.

A commercial installer may charge for services; the enforceable obligation to provide recipients with source and rights is determined by **each component's actual license**. Global publication of all private modifications is **not** an existing GPL obligation.
