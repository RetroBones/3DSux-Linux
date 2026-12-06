<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Alpha 1 package and license inventory

Copyright © 2026 RetroBones (this document's original presentation only).

**Updated 2026-12-07.** This is the 200-package retained XBPS inventory of the published Alpha 1 distribution, not a complete license clearance. Package declarations below are reproduced as recorded in the candidate metadata, including custom labels and mixed license expressions. They do not supersede original source/file-level terms. See [third-party notices](../THIRD_PARTY_NOTICES.md) and [license audit](LICENSE_AUDIT.md).

The architecture is Void Linux armv6l/glibc. 176 historical Void recipe groups and mapped source inputs are delivered in the [published source archive](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz). See the [release-specific declaration](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) for scope and evidence limits. The five removed firmware-related packages/metapackages are absent. Separately built components (kernel, ARM9 firmware, loader, custom fbdev, static WPA and BusyBox) are covered in the linked audit, not this XBPS table.

| Installed package version | Declared package license |
| --- | --- |
| acl-2.4.0_1 | LGPL-2.1-or-later |
| acpid-2.0.34_4 | GPL-2.0-or-later |
| attr-2.6.0_1 | LGPL-2.1-or-later |
| base-container-full-0.11_3 | Public Domain |
| base-files-0.146_1 | Public Domain |
| bash-5.3_2 | GPL-3.0-or-later |
| brotli-1.2.1_1 | MIT |
| btrfs-progs-6.11_1 | GPL-2.0-only, LGPL-2.1-or-later |
| bzip2-1.0.8_2 | bzip2-1.0.6 |
| ca-certificates-20250419+3.134_1 | GPL-2.0-or-later, MPL-2.0 |
| cairo-1.18.4_2 | LGPL-2.1-or-later, MPL-1.1 |
| coreutils-9.4_3 | GPL-3.0-or-later |
| dash-0.5.12_3 | BSD-3-Clause |
| dbus-libs-1.16.4_1 | GPL-2.0-or-later |
| dejavu-fonts-ttf-2.37_3 | MIT, custom:Public Domain |
| dhcpcd-10.5.3_1 | BSD-2-Clause |
| diffutils-3.12_1 | GPL-3.0-or-later |
| dnssec-anchors-20261013_1 | Public Domain |
| dosfstools-4.2_1 | GPL-3.0-or-later |
| e2fsprogs-1.47.2_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| e2fsprogs-libs-1.47.2_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| ethtool-7.1_1 | GPL-2.0-only |
| eudev-3.2.14_2 | GPL-2.0-or-later |
| eudev-libudev-3.2.14_2 | GPL-2.0-or-later |
| expat-2.11.0_1 | MIT |
| f2fs-tools-1.17.0_1 | GPL-2.0-only |
| file-5.46_2 | BSD-2-Clause |
| findutils-4.10.0_1 | GPL-3.0-or-later |
| font-alias-1.0.6_1 | MIT |
| font-util-1.4.2_1 | MIT |
| fontconfig-2.18.4_1 | MIT |
| freetype-2.15.0_1 | GPL-2.0-or-later OR FTL |
| fribidi-1.0.18_1 | LGPL-2.1-or-later |
| gawk-5.4.2_1 | GPL-3.0-or-later |
| gdk-pixbuf-2.42.12_2 | LGPL-2.1-or-later |
| glib-2.88.3_1 | LGPL-2.1-or-later |
| glibc-2.41_1 | GPL-2.0-or-later, LGPL-2.1-or-later, BSD-3-Clause |
| glibc-locales-2.41_1 | GPL-2.0-or-later, LGPL-2.1-or-later, BSD-3-Clause |
| gmp-6.3.0_1 | LGPL-3.0-or-later |
| graphite-1.3.14_1 | LGPL-2.1-or-later, GPL-2.0-or-later |
| grep-3.12_1 | GPL-3.0-or-later |
| gzip-1.15_1 | GPL-3.0-or-later |
| hwids-0.410_1 | GPL-2.0-or-later |
| iana-etc-20260409_1 | Public Domain |
| inih-63_1 | BSD-3-Clause |
| iproute2-7.1.0_1 | GPL-2.0-only |
| iptables-1.8.13_1 | GPL-2.0-or-later |
| iputils-20250605_1 | BSD-3-Clause, GPL-2.0-or-later |
| iw-6.17_1 | ISC |
| jbigkit-libs-2.2_2 | GPL-2.0-only |
| jwm-2.4.6_1 | MIT |
| kbd-2.9.0_1 | GPL-2.0-or-later |
| kmod-34.2_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| less-710_1 | GPL-3.0-or-later |
| libICE-1.1.2_1 | MIT |
| libSM-1.2.6_1 | MIT |
| libX11-1.8.14_1 | MIT |
| libXau-1.0.12_2 | MIT |
| libXaw-1.0.16_1 | MIT |
| libXcomposite-0.4.7_2 | X11 |
| libXdmcp-1.1.5_1 | MIT |
| libXext-1.3.7_1 | MIT |
| libXfont2-2.0.10_1 | MIT |
| libXft-2.3.9_2 | MIT |
| libXi-1.8.4_1 | MIT |
| libXinerama-1.1.6_1 | MIT |
| libXmu-1.3.1_1 | MIT |
| libXpm-3.5.19_1 | MIT |
| libXrandr-1.5.5_1 | MIT |
| libXrender-0.9.13_1 | MIT |
| libXt-1.3.1_2 | MIT |
| libXtst-1.2.6_1 | MIT |
| libarchive-3.8.11_1 | BSD-2-Clause |
| libatomic-14.2.1+20250405_4 | GFDL-1.2-or-later, GPL-3.0-or-later, LGPL-2.1-or-later |
| libblkid-2.41.4_1 | LGPL-2.1-or-later |
| libbpf-1.8.0_1 | LGPL-2.1-only, BSD-2-Clause |
| libcap-2.78_1 | GPL-2.0-only, BSD-3-Clause |
| libcap-ng-0.9.3_1 | LGPL-2.1-or-later |
| libcap-progs-2.78_1 | GPL-2.0-only, BSD-3-Clause |
| libcrypto3-3.5.10_1 | Apache-2.0 |
| libdatrie-0.2.14_1 | LGPL-2.1-or-later |
| libdav1d-1.5.5_1 | BSD-2-Clause |
| libdb-5.3.28_8 | BSD-4-Clause |
| libdrm-2.4.134_1 | MIT |
| libedit-20260512.3.1_1 | BSD-3-Clause |
| libelf-0.197_1 | GPL-3.0-or-later |
| libepoxy-1.5.10_1 | MIT |
| libevdev-1.14.0_1 | MIT |
| libfdisk-2.41.4_1 | LGPL-2.1-or-later |
| libffi-3.3_2 | MIT |
| libfontenc-1.1.10_1 | MIT |
| libgbm-26.2.8_1 | MIT, LGPL-2.1-or-later |
| libgcc-14.2.1+20250405_4 | GFDL-1.2-or-later, GPL-3.0-or-later, LGPL-2.1-or-later |
| libglvnd-1.7.0_1 | custom:MIT-alike |
| libgudev-238_1 | LGPL-2.1-or-later |
| libharfbuzz-15.2.0_1 | MIT |
| libicu78-78.3_1 | ICU |
| libinput-1.31.3_2 | MIT |
| libjpeg-turbo-3.1.4.1_1 | IJG, BSD-3-Clause, Zlib |
| libkmod-34.2_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| liblastlog2-2.41.4_1 | LGPL-2.1-or-later |
| libldap-2.6.10_1 | OLDAP-2.0 |
| libldns-1.9.2_1 | BSD-3-Clause |
| liblz4-1.10.0_1 | BSD-2-Clause AND GPL-2.0-or-later |
| liblzma-5.8.4_1 | Public Domain, GPL-2.0-or-later, GPL-3.0-or-later, LGPL-2.1-or-later |
| libmagic-5.46_2 | BSD-2-Clause |
| libmnl-1.0.5_1 | LGPL-2.1-or-later |
| libmount-2.41.4_1 | LGPL-2.1-or-later |
| libnetfilter_conntrack-1.1.1_1 | GPL-2.0-or-later |
| libnfnetlink-1.0.2_1 | GPL-2.0-only |
| libnftnl-1.3.1_1 | GPL-2.0-or-later |
| libnl3-3.12.0_1 | LGPL-2.1-only |
| libpcap-1.11.1_1 | BSD-3-Clause |
| libpciaccess-0.19_1 | MIT |
| libpcre2-10.49_1 | BSD-3-Clause |
| libpng-1.6.59_1 | Libpng |
| libreadline8-8.2.010_1 | GPL-3.0-or-later |
| librsvg-2.59.2_2 | LGPL-2.1-or-later |
| libsasl-2.1.28_3 | BSD-3-Clause-Attribution |
| libsharpyuv-1.6.0_3 | BSD-3-Clause |
| libsmartcols-2.41.4_1 | LGPL-2.1-or-later |
| libssl3-3.5.10_1 | Apache-2.0 |
| libstdc++-14.2.1+20250405_4 | GFDL-1.2-or-later, GPL-3.0-or-later, LGPL-2.1-or-later |
| libthai-0.1.30_1 | LGPL-2.1-or-later |
| libtirpc-1.3.8_2 | BSD-3-Clause |
| liburcu-0.15.7_1 | LGPL-2.1-or-later |
| libusb-1.0.29_1 | LGPL-2.1-or-later |
| libutempter-1.2.1_2 | LGPL-2.1-or-later |
| libuuid-2.41.4_1 | BSD-3-Clause |
| libwacom-2.20.1_1 | MIT |
| libwebp-1.6.0_3 | BSD-3-Clause |
| libxbps-0.60.7_1 | BSD-2-Clause, BSD-3-Clause, ISC |
| libxcb-1.17.0_1 | MIT |
| libxcrypt-4.4.38_1 | LGPL-2.1-or-later, BSD-3-Clause, BSD-2-Clause, 0BSD, Public Domain |
| libxcrypt-compat-4.4.38_1 | LGPL-2.1-or-later, BSD-3-Clause, BSD-2-Clause, 0BSD, Public Domain |
| libxcvt-0.1.3_1 | MIT |
| libxkbfile-1.2.0_1 | MIT |
| libxml2-2.13.8_3 | MIT |
| libxshmfence-1.3.3_2 | MIT |
| libzstd-1.6.0_1 | BSD-3-Clause, GPL-2.0-or-later |
| lua54-5.4.9_1 | MIT |
| lzo-2.10_3 | GPL-2.0-or-later |
| man-pages-6.17_1 | GPL-2.0-or-later |
| mdocml-1.14.6_10 | ISC |
| mit-krb5-libs-1.21.3_1 | MIT |
| mkfontscale-1.2.4_1 | MIT |
| mtdev-1.1.7_1 | MIT |
| ncurses-6.6_1 | MIT |
| ncurses-base-6.6_1 | MIT |
| ncurses-libs-6.6_1 | MIT |
| nettle-3.10.2_1 | GPL-2.0-or-later, GPL-3.0-or-later |
| nvi-1.81.6_19 | BSD-3-Clause |
| openssh-10.6p2_1 | BSD-2-Clause, ISC |
| openssl-3.5.10_1 | Apache-2.0 |
| pam-1.5.3_4 | BSD-3-Clause |
| pam-base-0.4_3 | Public Domain |
| pam-libs-1.5.3_4 | BSD-3-Clause |
| pango-1.56.3_2 | LGPL-2.1-or-later |
| pango-xft-1.56.3_2 | LGPL-2.1-or-later |
| pciutils-3.14.0_1 | GPL-2.0-or-later |
| pixman-0.46.4_1 | MIT |
| procps-ng-4.0.6_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| removed-packages-0.1.20261127_1 | Public Domain |
| run-parts-5.23.2_1 | GPL-2.0-or-later |
| runit-2.3.1_2 | BSD-3-Clause |
| runit-void-20250212_4 | CC0-1.0 |
| sed-4.10_1 | GPL-3.0-or-later |
| shadow-4.8.1_3 | BSD-3-Clause |
| shared-mime-info-2.4_2 | GPL-2.0-or-later |
| sqlite-3.54.1_1 | Public Domain |
| sudo-1.9.17p2_1 | ISC |
| tar-1.35_2 | GPL-3.0-or-later |
| tiff-4.7.2_1 | libtiff |
| traceroute-2.1.6_1 | GPL-2.0-or-later, LGPL-2.1-or-later |
| tzdata-2026f_1 | Public Domain |
| usbutils-019_1 | GPL-2.0-only |
| util-linux-2.41.4_1 | GPL-2.0-or-later |
| util-linux-common-2.41.4_1 | LGPL-2.1-or-later |
| void-artwork-20221013_1 | custom:Public Domain |
| which-2.25_1 | GPL-3.0-or-later |
| wpa_supplicant-2.12.1_1 | BSD-3-Clause |
| xauth-1.1.5_1 | MIT |
| xbps-0.60.7_1 | BSD-2-Clause, BSD-3-Clause, ISC |
| xbps-triggers-0.131_1 | Public Domain |
| xdpyinfo-1.4.0_1 | MIT |
| xf86-input-evdev-2.11.0_1 | MIT |
| xf86-input-libinput-1.5.0_1 | MIT |
| xf86-video-fbdev-0.5.1_1 | MIT |
| xfsprogs-6.19.0_1 | LGPL-2.1-or-later |
| xinit-1.4.4_1 | MIT |
| xinput-1.6.4_1 | MIT |
| xkbcomp-1.5.0_1 | MIT |
| xkeyboard-config-2.49_1 | MIT |
| xorg-minimal-1.2_2 | MIT |
| xorg-server-21.1.26_1 | MIT, BSD-3-Clause |
| xorg-server-common-21.1.26_1 | MIT, BSD-3-Clause |
| xprop-1.2.8_1 | MIT |
| xrandr-1.5.4_1 | MIT |
| xterm-413_1 | MIT, X11 |
| zlib-1.4_1 | Zlib |

## Additional components outside the XBPS inventory (R085)

These are not counted among the 200 retained XBPS packages.

| Component | License | Candidate provenance |
| --- | --- | --- |
| wifi-config (3DSux R079) | AGPL-3.0-or-later | Modified shell source from [upstream `042c637`](https://github.com/DennisSchulmeister/wifi-config/tree/042c637d9ba058b1031a0d57f5657901a5300f4f) plus local launcher |
| dialog-1.3.20260107_1.armv6l | LGPL-2.1-only (Void recipe declaration) | Standalone executable from retained signed Void package; see [recipe](https://github.com/void-linux/void-packages/blob/master/srcpkgs/dialog/template) |

Matching source and original notices for these additions must be included in the release-specific source and notice review. The previous 200-package inventory remains unchanged.

The exact source and notice bundle must accompany the approved release as required by the applicable licenses. This table is a public inventory, not a substitute for complete license texts, copyright notices, source code, build scripts or installation information.
