<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Alpha 1 release status

Copyright © 2026 RetroBones (this document).

**Published 2026-12-07 (EET)** as an experimental public pre-release: [Alpha 1](https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1). The experimental PICA200 accelerated driver is excluded.

## Recorded release evidence

- R093.1 final physical installation: user-confirmed. Earlier development testing demonstrated Nintendo boot and recovery on the reference hardware; no new recovery test is implied here.
- R094 distribution and source archives: host packaging and readback passed.
- R095: exact distribution/source-file correspondence, explicit project code licensing, GCC recipe and BusyBox packaging checks passed.
- Public release: all four assets uploaded, public status verified, SHA-256 digests match the accepted R094/R095 reports.
- Installation instructions, backup and recovery guidance, known limitations: [Installation guide](INSTALL.md).
- Source and notices: [matching source archive](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz), [release-specific license/source correspondence with readback evidence](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md), [license audit](LICENSE_AUDIT.md), [package inventory](ALPHA1_PACKAGE_LICENSES.md) and [third-party notices](../THIRD_PARTY_NOTICES.md).

## Continuing limitations

The reference hardware is the European New Nintendo 3DS XL (RED-001). Other models and regions remain unverified. Proprietary Nintendo WLAN firmware is excluded from distribution and must be obtained locally from the owner's console. No new claim of comprehensive private-content or legal compliance review is made. Historical firmtool revision, generated BusyBox configuration and actual GCC build options remain documented evidence limitations. Investigate any concrete source or notice gaps and publish corrections if required.

Future releases must repeat artifact verification, hardware acceptance, source/notice and private-content review, and explicit release approval.
