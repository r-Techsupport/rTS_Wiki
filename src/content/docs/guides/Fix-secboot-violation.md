---
title: Fixing the Secure Boot Violation Error
description: If you cannot boot into Windows and face a screen that states "Secure Boot Violation", especially after enabling secure boot, please follow the instructions below.
sidebar:
    hidden: false
has_children: false
parent: General Guides
pagefind: true
last_modified_date: 2026-12-28
---

> [!IMPORTANT] Important
>
> The easiest way to fix this error is to simply [update the BIOS](../bios-update) and observe if the latest BIOS actually addresses this issue!
>
> <details>
> <summary>What actually causes this error?</summary>
>   This error means that the UEFI firmware (AKA BIOS) refused to execute a pre-boot binary because the signature cannot be verified against the BIOS databases, usually due to expired certificates.
>
> The most common cause of this particular screen is usually due to a Windows update requiring a specific TPM version, which the current BIOS version lacks, hence requiring an update.
> </details>

There are 2 manual methods to recover from this error.

## Method 1: Microsoft Secure Boot Recovery Utility

1. On a functional device running Windows, navigate to the folder: `C:\Windows\Boot\EFI` (copy-paste this into the top bar of file explorer). In here, locate the `SecureBootRecovery.efi` file and copy it.
2. Format a USB flash drive of any size to "FAT32". There are two methods:
   - One way is to right click the USB drive in File explorer, select "Format", and ensure the File system is selected as "FAT32".
   - Alternatively, you can follow [the diskpart guide to manually format it via CMD](../../factoids/diskpart-clean)

   > [!CAUTION] Caution
   >
   > All data on the USB drive WILL be wiped! Ensure that all the data on this drive is backed up beforehand!
3. In the newly formatted USB drive, create a folder named "EFI", then create a "BOOT" folder inside of "EFI".
4. Now paste the file from step 1 into the "BOOT" folder on the USB. Rename this file to `bootx64.efi`.
5. Go to BIOS (or the boot load menu) and select the USB as the primary boot option and boot it on the affected/problematic system. This will run the utility. After your system restarts, unplug the USB. Windows should now boot normally afterwards.

For more information, follow the images below:
![../../../assets/Secboot-violation/MS_secboot_rec_util.png](../../../assets/Secboot-violation/MS_secboot_rec_util.png)

## Method 2: Manual enrollment of keys in BIOS

This method requires navigating the BIOS and manually enrolling the key via BIOS.

> [!NOTE] Information
>
> Note that the following steps are different for different motherboards. The current example below will utilize ASUS as a reference (most BIOS's have a similar structure/layout typically).

1. Enter the BIOS, find the menu titled "Secure Boot" (or "Secure Boot Settings"). Normally this will be in the "Advanced" menu of the BIOS.
2. Set the Secure Boot Mode to "**CUSTOM**"!
3. Enter Key Management.
4. Under "DB Management" (which stands for "Database Management"), press the *Enter* key and select "Append Key".
    - It will ask you if you want to load from a database. Select "No".
5. You will now see a rudimentary file explorer with a bunch of drives listed on the side. Find the drive where the EFI partition is located (typically the C drive).
6. Navigate to `EFI\Microsoft\Boot`.
7. Select `bootmgfw.efi`.
8. Select `EFI PE / COFF Image` or its equivalent.
9. A "GUID" image will now appear. Press *Enter*.
10. Select "Save and Exit" once done, and exit BIOS. This should fix the error.
