<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Independent pre-release review brief

Copyright © 2026 RetroBones (this document).

Review `RetroBones/3DSux-Linux` as a **pre-beta, documentation-only release repository** until an installable release is published. A documentation-only public preview is separate from beta approval. The source-of-truth development repository is private; request authorized access or a sanitized source export if required rather than assuming private references are readable. Do not change repository visibility or publish binaries without explicit owner approval. Source of technical evidence: `RetroBones/3DSux`, branch `feature/pica200-mesa-driver`, and pinned upstream commits in `UPSTREAMS.md`.

## Review work

1. Check claims in `README.md` against the newest tested physical RED-001 evidence; distinguish hardware PASS, host-build success and proposals.
2. Verify original upstream `firm_linux_loader` license text **and** README's GPLv2-or-later permission. Inspect exact compiled loader files, patches and vendored third-party code.
3. Verify `arm9linuxfw` GPLv2 and investigate whether *any* original contributor licensed actual compiled files as `or later`; do not assume.
4. Confirm the twelve `mesa/pica200/` files' SPDX MIT declarations and inspect every additional generated/modified Mesa target file and source header. Evaluate potential proprietary downstream forks under prior MIT grants.
5. Examine Linux kernel GPL-2.0-only and related linking/combined-work constraints, without pretending a distribution aggregate is one GPL-3.0 work.
6. Validate potential provenance / attribution requirements vs permitted GPL clauses; distinguish desired features from legally enforceable terms.
7. Audit `LICENSE`, `LICENSES/*`, `THIRD_PARTY_NOTICES.md`, package manifests (when available), missing copyright statements, corresponding source delivery, and third-party license notices.
8. Confirm runtime vs development-only dependencies, including boot9strap, Luma3DS, GodMode9 and Homebrew Launcher.
9. Check that no proprietary 3DS firmware, secrets, actual private console details or unsafe deployment commands were included.
10. Report findings with severity, exact file/path/line, upstream evidence, an actionable fix and clear **verified/unverified** classification.

**Do not assume** the license audit is legal approval. Do not replace missing test evidence with assumptions. The first beta remains blocked until explicit owner review and approval.
