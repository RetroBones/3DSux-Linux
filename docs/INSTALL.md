<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
<!-- Copyright 2026 RetroBones (this document) -->
# 3DSux Alpha 1 – Installation Guide

Follow the numbered steps below. The step numbers match the English-language installer, and optional steps retain their numbers even when skipped.

## Download and extract

Download 3DSux Alpha 1 from the official [Alpha 1 release page](https://github.com/RetroBones/3DSux-Linux/releases/tag/alpha1).

| Download | Purpose | Size |
| --- | --- | ---: |
| [**3DSux-Alpha1.tar.gz**](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1.tar.gz) | Linux distribution and installer | 144 MB |
| [3DSux-Alpha1-sources.tar.gz](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/3DSux-Alpha1-sources.tar.gz) | Matching source code and build information | 1.41 GB |
| [ALPHA1-SOURCE-AND-LICENSES.md](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/ALPHA1-SOURCE-AND-LICENSES.md) | License declaration and source correspondence | |
| [SHA256SUMS](https://github.com/RetroBones/3DSux-Linux/releases/download/alpha1/SHA256SUMS) | SHA-256 checksums | |

Download the distribution archive and checksum file. Read the accompanying source/license declaration. The matching source archive is available without charge but is not required for installation. Do not select GitHub's automatically generated **Source code (zip)** or **Source code (tar.gz)** archives: they are not the installable distribution.

Save `SHA256SUMS` in the same directory as the distribution and verify the archive before extraction:

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

The check for `3DSux-Alpha1.tar.gz` must report `OK`. Do not use the archive if verification fails.

On your Linux computer, open a terminal in the directory containing the downloaded archive and run:

```bash
tar -xzf 3DSux-Alpha1.tar.gz
cd 3DSux-Alpha1
```

Keep the installer and the included distribution files together. No separate Linux image, Git clone or kernel build is required. After checking the prerequisites below, launch the installer as described in step 01.

## 00 – Prerequisites

Before starting the installation, make sure you have the following.

### SD card

- Minimum capacity: **8 GB**
- Recommended capacity: **16 GB or larger**
- Partition table: MBR (MS-DOS)
- File system: FAT32, with a single partition

Prepare the FAT32 partition with 1 MiB of free space before it and use the remaining capacity for the partition.

It is strongly recommended to use a separate SD card for 3DSux and keep your original Nintendo 3DS SD card untouched. The installer will repartition the selected card during installation.

### Console requirements

- **boot9strap** – Must already be installed on your console. This allows the console to boot custom firmware and alternative operating systems.
- **Luma3DS** – Required to launch 3DSux.
- **GodMode9** – Required for extracting the Wi-Fi firmware from your console.

If Luma3DS or GodMode9 is missing from your SD card, the 3DSux installer can automatically download and install the required files. An internet connection is required for automatic downloads.

The installer does not install boot9strap itself. If your console has not yet been modified, or you are unsure whether boot9strap is installed, please refer to [3DS Hacks Guide](https://3ds.hacks.guide/).

## 01 – System requirements

The 3DSux installer runs on Linux and uses a terminal-based user interface. A graphical desktop environment is not required.

Start the installer by running the following command from the extracted installation directory:

```bash
sh install.sh
```

The installer automatically checks for the required software and system utilities. If any dependencies are missing, it will display a list of the required packages and provide installation suggestions for common Linux distributions.

You will need Python 3.10 or newer with curses support, a compatible Linux system and at least 5 GiB of free host storage. The installer also requires sudo for disk operations. Run it as a regular user, not as root.

You can check the requirements separately:

```bash
sh install.sh --requirements
```

Use the arrow keys to navigate, Enter to confirm your selection, and Esc to cancel.

## 02 – Welcome

Read the introductory information before proceeding.

Make sure you are using a separate SD card intended for 3DSux. Keep your original Nintendo 3DS SD card in a safe place.

Close any file managers accessing the SD card and disable automatic mounting of removable storage if necessary.

## 03 – Console prerequisites

Confirm that boot9strap is already installed on your console.

If you are unsure, follow the [Checking for CFW](https://3ds.hacks.guide/checking-for-cfw.html) instructions before continuing.

The installer does not install boot9strap or modify the console's internal NAND storage.

## 04 – Select SD card

Insert your prepared SD card into your computer.

The installer automatically detects compatible removable storage devices. If only one suitable device is detected, it will be selected automatically. If multiple devices are available, select the correct one using the arrow keys.

Always verify the device name, model and capacity before proceeding.

If the card is not detected, check that it has a single MBR FAT32 partition as described in step 00. The installer does not currently prepare an unpartitioned card.

## 05 – Check SD card

The installer checks the SD card's partition layout and existing files.

A recovery copy of the card's existing contents is created on your computer. The installer also checks whether the required Luma3DS and GodMode9 files are present.

The recovery copy is limited to 512 MiB and 4,096 entries. Do not use a card containing your original Nintendo game library.

No repartitioning takes place during this step.

## 06 – Missing CFW files

*This step is skipped if all required files are already present.*

If Luma3DS or GodMode9 files are missing, the installer offers to download and install them automatically. The installer uses the tested Luma3DS 13.5 and GodMode9 2.2.3 versions for these downloads.

The downloaded files are verified before being copied to the SD card. Existing files are not overwritten.

If automatic downloading fails, the installer provides instructions for completing this step manually:

- [Restoring or updating CFW](https://3ds.hacks.guide/restoring-updating-cfw.html)
- [GodMode9 2.2.3](https://github.com/d0k3/GodMode9/releases/tag/v2.2.3)

## 07 – Verify console CFW

Before installing 3DSux, make sure that your console can boot correctly using the selected SD card.

Leave the installer running on your computer.

1. Insert the SD card into your powered-off Nintendo 3DS.
2. Hold SELECT while pressing POWER to open the Luma3DS configuration menu.
3. Confirm that Luma3DS has booted from the SD card.
4. Save and exit, then verify that the Nintendo HOME Menu loads normally.
5. Power off the console.
6. Hold START while pressing POWER to open GodMode9 or the Luma3DS chainloader.
7. Verify that GodMode9 starts successfully.
8. Power off the console and return the same SD card to your computer.

**Note:** The Luma3DS configuration menu may appear instead of GodMode9. If this happens, scroll down to **Boot Chainloader**, press A, select **GodMode9** and press A again.

Do not approve any NAND write or setup prompts during these checks.

Select **Continue** in the installer.

You do not need to restart the installer. If these checks have already been completed, simply confirm that everything works.

## 08 – Network setup

Choose whether to install 3DSux with or without Wi-Fi support.

- **Offline installation:** Installs 3DSux without Wi-Fi support.
- **Wi-Fi installation:** Enables Wi-Fi support using firmware extracted from your own Nintendo 3DS.

The required Nintendo Wi-Fi firmware is not included in the 3DSux distribution. It must be extracted directly from your console.

You do not need to enter your Wi-Fi network name or password during installation. Network configuration is performed on the console after installation.

If you choose an offline installation, steps 09–11 will be skipped.

## 09 – Extract Wi-Fi firmware

Select **Prepare extraction script**.

The installer copies a small GodMode9 script to your SD card. This script copies the Nintendo Wi-Fi module from your console's internal storage so that the installer can extract the required firmware.

The extraction process does not modify the console's NAND. The automatic extraction procedure uses the tested GodMode9 2.2.3 version.

## 10 – Run extraction on your 3DS

Leave the installer running on your computer.

1. Insert the SD card into your powered-off Nintendo 3DS.
2. Hold START while pressing POWER.
3. Launch GodMode9.

**Note:** In some cases, the Luma3DS configuration menu may appear instead of GodMode9. If this happens, scroll down to **Boot Chainloader** and press A. Select **GodMode9** from the chainloader menu and press A again.

4. Press HOME to open the GodMode9 menu.
5. Select **Scripts**.
6. Select **3dsux-wlan**.
7. Confirm the extraction and wait for it to complete.
8. Power off the console.
9. Return the same SD card to your computer.

Select **Continue** in the installer.

The installer automatically detects and verifies the extracted files before proceeding to the next step. There is no need to restart the installer.

If the card or the extracted files are not detected, follow the on-screen instructions and select Continue again.

## 11 – Wi-Fi firmware ready

The installer verifies the extracted firmware and prepares the files required by the 3DSux Wi-Fi driver.

Confirm that the firmware was extracted from the console on which you intend to use 3DSux.

If the firmware cannot be verified or is unsupported, the installer will stop the Wi-Fi preparation process. You can restart the installer and choose an offline installation instead.

Do not share the extracted firmware or private installation files.

## 12 – Ready to prepare

The installer now prepares the 3DSux installation files and calculates the appropriate partition sizes for your SD card.

The installation consists of two partitions:

- **FAT32:** Contains the Nintendo 3DS boot files, Luma3DS, GodMode9 and the 3DSux boot files.
- **ext4:** Contains the Linux operating system, applications and user files.

Partition sizes are automatically adjusted according to the capacity of your SD card.

The installer prepares and verifies the installation images before making any destructive changes to the card.

## 13 – Confirm installation

This is the final confirmation before installation begins.

The installer displays the selected device and its capacity.

**WARNING: The selected SD card will be repartitioned and its existing data will be erased.**

The verified recovery files will be restored to the new FAT32 partition.

Make absolutely sure that the correct SD card is selected.

Select **Yes** to begin the installation or **No** to cancel. No is the default selection.

## 14 – Write and verify

The installer writes the prepared partitions and operating system to your SD card.

During this process, it also verifies the written data, expands the Linux file system to use the available space and checks both file systems for errors.

Depending on the speed and capacity of your SD card, this process may take some time.

Do not remove the SD card, close the installer or disconnect the card reader during this step.

If installation fails, preserve the installation report and recovery backup. Do not boot a partially written card or immediately retry the installation.

## 15 – Installation complete

Once the installation and verification processes have completed successfully, the installer automatically unmounts the SD card.

You can now safely remove it from your computer and insert it into your powered-off Nintendo 3DS.

Keep the private recovery backup on your computer.

**Note:** On the first boot, the Luma3DS configuration menu may appear instead of the chainloader. If this happens, scroll down to **Boot Chainloader**, press A, select **3DSux** and press A again.

## 16 – First boot

To start 3DSux:

1. Hold START while pressing POWER.
2. Select **3DSux** from the Luma3DS chainloader.
3. Wait for Linux to finish booting.

During the first boot, you will be asked to create a regular user account and set the user and root passwords. Both must be nonempty and may be identical. Use strong passwords if other people can access the console or SD card.

The regular user account is intended for everyday use and can run `sudo` using its own password. The root password is used for tasks such as configuring Wi-Fi and shutting down the system with `su`.

Once the initial setup is complete, log in using your newly created user account.

## 17 – Desktop and Wi-Fi

### Starting the desktop

To launch the graphical desktop environment, enter:

```bash
3dsux-desktop
```

3DSux uses JWM, a lightweight window manager suitable for the limited hardware resources of the Nintendo 3DS.

### Desktop controls

- **Circle Pad and C-Stick:** Mouse pointer controls.
- **ZL and ZR:** Mouse buttons.
- **D-Pad:** Arrow keys in the appropriate input mode.
- **Touchscreen:** On-screen keyboard.
- **SELECT:** Switch between input modes.
- **START:** Enter key.

### Connecting to Wi-Fi

If you selected Wi-Fi installation, open **Wi-Fi** from the JWM menu.

Alternatively, you can launch the Wi-Fi configuration utility from a terminal:

```bash
wifi-config
```

Enter your root password when prompted, scan for available wireless networks, select your network and enter its password.

Saved networks will be connected automatically on subsequent boots.

WPA2-PSK with CCMP encryption is currently supported.

**Known issue:** Wi-Fi initialization may take a little while after booting, and scanning for available WPA/WPA2 access points may initially fail or return an empty list. If the Wi-Fi configuration utility reports that the service is not ready or fails to find your network, close it, wait approximately 30 seconds, reopen it and scan again. You may need to restart `wifi-config` several times before available networks are detected. Saved credentials do not need to be re-entered.

## 18 – Recovery and shutdown

### Shutting down 3DSux

Exit the graphical desktop environment normally and enter the following command in the terminal:

```bash
su -c poweroff
```

Enter your root password when prompted.

Always shut down the operating system properly before removing the SD card.

### Returning to Nintendo 3DS mode

3DSux does not replace the original Nintendo 3DS operating system.

To return to the Nintendo HOME Menu, shut down 3DSux and power on the console normally, without holding START.

### Accessing GodMode9

Hold START while powering on the console and select GodMode9 from the Luma3DS chainloader.

If the Luma3DS configuration menu appears, select **Boot Chainloader > GodMode9**.

Your original Nintendo 3DS SD card can also be reinserted while the console is powered off.

---

## Current limitations

3DSux Alpha 1 is an early development release. Some hardware features are not yet supported, and unexpected issues may occur.

- The desktop currently uses software rendering. Hardware-accelerated PICA200 graphics are not included in Alpha 1.
- Wi-Fi support is limited to the currently supported firmware and network configurations.
- SSH access is disabled.
- Development and physical testing have been performed on a European New Nintendo 3DS XL. Other models and regions have not yet been fully validated.
- Compatibility with every Linux distribution has not been verified.

When reporting installation problems, please include the relevant **installation step number**, the error message, your Linux distribution and the installer-result.json report if available. Do not share passwords, extracted Nintendo firmware or private installation images.
