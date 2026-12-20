# Lab 2: USB Image Acquisition and Hash Verification

| | |
| --- | --- |
| **Student** | Sharon Omowumi |
| **Registration number** | FDFC2617050 |
| **Course** | WADF202, Computer and Digital Forensics |
| **Cohort** | FCDF-COHORT-11, L1/S2 |
| **Institution** | International Cybersecurity & Digital Forensics Academy (ICDFA) |
| **Date of examination** | 19 December 2026 |
| **Platform** | Windows 11 virtual machine (VirtualBox), FTK Imager 8.3.1.6 |

## Contents

1. [Introduction and objectives](#1-introduction-and-objectives)
2. [Evidence preparation](#2-evidence-preparation)
3. [Evidence acquisition record](#3-evidence-acquisition-record)
4. [Source USB identification](#4-source-usb-identification)
5. [Image acquisition](#5-image-acquisition)
6. [Hash verification](#6-hash-verification)
7. [Image validation](#7-image-validation)
8. [Risks of low-level imaging tools](#8-risks-of-low-level-imaging-tools)
9. [Reflection](#9-reflection)
10. [Conclusion](#10-conclusion)
11. [Required evidence checklist](#11-required-evidence-checklist)

## 1. Introduction and objectives

This report documents the forensic acquisition of a USB flash drive under controlled laboratory conditions. The examiner acted as a junior digital forensic trainee.

Forensic disk imaging creates a bit-for-bit copy of a storage device. Unlike an ordinary file copy, it also captures deleted data, unallocated space, slack space and file system metadata. Analysis can then be done on the image, leaving the original evidence unaltered.

The objectives were to:

1. Prepare and document controlled USB evidence.
2. Acquire a forensic image of the whole USB device.
3. Compare hashes of the source and the image.
4. Confirm that the expected evidence file is present in the image.

## 2. Evidence preparation

The test USB was connected to the Windows 11 virtual machine and appeared as drive E:.

**Figure 1. USB visible on the acquisition system (17:58)**

<img width="1335" height="757" alt="Screenshot 2026-12-19 175819" src="https://github.com/user-attachments/assets/ce553620-f782-421e-a711-ed9a9d8b954b" />


The brief requires a folder named `CIP-B102-Lab4-Evidence` containing `sharon_omowumi.txt`. The text file must hold the student's full name, registration number, the date and a statement that the USB was prepared for a controlled forensic acquisition lab.

> **Figure 2. Evidence folder and text file on the USB**

<img width="1531" height="788" alt="Screenshot 2026-12-19 180632" src="https://github.com/user-attachments/assets/8c93a39a-324d-4e2f-be2a-71261777fa31" />


> **Figure 3. Contents of `sharon_omowumi.txt`**

<img width="926" height="776" alt="Screenshot 2026-12-19 180756" src="https://github.com/user-attachments/assets/d1926760-ef06-4da8-8dca-2f36e53dceb5" />


## 3. Evidence acquisition record

| Field | Entry |
| --- | --- |
| Case/Lab ID | CIP-B102-Lab2 |
| Student name | Sharon Omowumi |
| USB brand/description | "VendorCo ProductCode USB Device" |
| USB capacity | 29.30 GB as shown in Disk Management; FAT32 volume of 31,440,470,016 bytes |
| Date and time prepared | 18 December 2026, |
| Acquisition method | FTK Imager, physical drive, `[CONFIRM: Raw (dd)]` |
| Tool and version | Exterro FTK Imager 8.3.1.6 |
| Image filename | `[ENTER full filename, begins CIPB102_Lab2_Sharo...]` |
| Image storage location | `C:\CIP-B102-Lab2\Foresnsic_Images\` (folder name spelled as created) |
| Hash algorithms used | MD5 and SHA-1 (FTK Imager); SHA-256 `[PENDING]` |
| Write protection | `[CONFIRM: write blocker or read-only setting used, or none]` |

**Figure 4. FTK Imager version (18:08)**

<img width="1593" height="818" alt="Screenshot 2026-12-19 180847" src="https://github.com/user-attachments/assets/01fcb6dc-9ef2-4037-8588-2caef998158e" />


> **Figure 5. Evidence item information entered in FTK Imager**

<img width="1131" height="764" alt="Screenshot 2026-12-19 181606" src="https://github.com/user-attachments/assets/35da886b-0737-4d31-a22f-3fd759b88899" />


## 4. Source USB identification

The source was checked in three places before acquisition, because imaging the wrong device would make the evidence invalid.

| Check | System disk | Source USB |
| --- | --- | --- |
| Disk Management | Disk 0, Basic, 79.98 GB | Disk 1, Removable, 29.30 GB, FAT32 (E:) |
| Device Manager | VBOX HARDDISK | VendorCo ProductCode USB Device |
| FTK Imager | `\\.\PHYSICALDRIVE0` | `\\.\PHYSICALDRIVE1` |

"VendorCo ProductCode" is a generic identifier rather than a real brand, so the device was identified by its removable type, size and USB connection.

**Figure 6. USB shown as Disk 1, Removable**

<img width="1539" height="765" alt="Screenshot 2026-12-19 181833" src="https://github.com/user-attachments/assets/ff76b68e-6f47-40e6-bfd9-ad91e3278c74" />


**Figure 7. USB hardware IDs in Device Manager**

<img width="722" height="458" alt="Screenshot 2026-12-19 182107" src="https://github.com/user-attachments/assets/c5fd5c2c-74cf-4c16-9f60-3157b9b63672" />


**Figure 8. Working folder for the lab on the computer**

<img width="649" height="506" alt="Screenshot 2026-12-19 184331" src="https://github.com/user-attachments/assets/bd7b81fc-f53d-438d-b585-d7aa24f3a629" />


**Figure 9. Drives offered by FTK Imager**

<img width="1586" height="790" alt="Screenshot 2026-12-19 191641" src="https://github.com/user-attachments/assets/36302426-2eae-4891-a7c5-522e62e60f9e" />


**Figure 10. Source USB selected as PHYSICALDRIVE1**

<img width="1540" height="774" alt="Screenshot 2026-12-19 200416" src="https://github.com/user-attachments/assets/b1ea38df-611f-493b-94b7-1691a2241a8a" />


## 5. Image acquisition

### 5.1 Configuration

The physical drive was chosen so that the image covers the whole device, including the partition table and unallocated space. The destination was the computer's C: drive, not the source USB. **Verify images after they are created** was enabled.

**Figure 11. Image source and verification option (18:43)**

![Create Image dialog with PHYSICALDRIVE1 and verification enabled](screenshots/08-verify-enabled.png)

> **[SCREENSHOT PENDING] Figure 12. Image destination, type, filename and fragment size**
> Save as `screenshots/14-image-destination.png`

<!-- ![Image destination settings](screenshots/14-image-destination.png) -->

### 5.2 First attempt: failed

The first acquisition stopped after 23 minutes 56 seconds. The visible part of the status read "Failure: The specified network resource or device is no longe…", which indicates that Windows lost its connection to the USB during imaging. The progress bar had not reached the end, so this attempt did not produce a complete image.

**Figure 13. Failed first acquisition (19:16)**

![FTK Imager reporting a failure after 23 minutes 56 seconds](screenshots/09-first-attempt-failed.png)

Cause: `[ENTER if known, e.g. USB disconnected from the virtual machine]`

Action taken: `[ENTER what was changed before the second attempt, and whether the partial image was deleted]`

### 5.3 Second attempt

| Result | Observed value |
| --- | --- |
| Start time | `[ENTER]` |
| End time | `[ENTER]` |
| Sector count | `[ENTER from the FTK Imager summary]` |
| Bad blocks | None found in image |

> **[SCREENSHOT PENDING] Figure 14. Acquisition completed successfully**
> Save as `screenshots/15-acquisition-complete.png`

<!-- ![Completed acquisition](screenshots/15-acquisition-complete.png) -->

> **[SCREENSHOT PENDING] Figure 15. Image file or files in the destination folder**
> Save as `screenshots/16-image-files.png`

<!-- ![Image files in the destination folder](screenshots/16-image-files.png) -->

## 6. Hash verification

A cryptographic hash is a fixed-length value calculated from data. Changing even one bit produces a different value, so matching hashes show that two sets of data are identical. SHA-256 is the strongest of the three algorithms here, because practical collisions are known for both MD5 and SHA-1.

### 6.1 FTK Imager verification

The report hash is the value FTK Imager recorded while reading the source USB. The computed hash is calculated afterwards by reading the finished image.

| Algorithm | Report hash (source, during acquisition) | Computed hash (image) | Result |
| --- | --- | --- | --- |
| MD5 | `abe123ac6be39e30ef844fcf37309ea2` | `abe123ac6be39e30ef844fcf37309ea2` | **Match** |
| SHA-1 | `c0e8880fcba403ba5e4ad26e1c7d36e27d9d0fca` | `c0e8880fcba403ba5e4ad26e1c7d36e27d9d0fca` | **Match** |

**Figure 16. FTK Imager verification results (20:04)**

![Drive/Image Verify Results showing matching MD5 and SHA-1 hashes and no bad blocks](screenshots/10-verify-results.png)

> **[SCREENSHOT PENDING] Figure 17. Top of the verification window, showing image name and sector count**
> Save as `screenshots/17-verify-results-top.png`

<!-- ![Top of the verification results](screenshots/17-verify-results-top.png) -->

### 6.2 SHA-256 verification

The FTK Imager results above do not include SHA-256, so it was calculated separately.

| Item | SHA-256 |
| --- | --- |
| Source USB | `[PASTE]` |
| Acquired image | `[PASTE]` |
| Result | `[MATCH / NO MATCH]` |

Tool used: `[ENTER]`

`[If the values do not match, explain the likely cause here. Otherwise delete this line.]`

> **[SCREENSHOT PENDING] Figure 18. SHA-256 of the source USB and the image**
> Save as `screenshots/18-sha256.png`

<!-- ![SHA-256 hashes of source and image](screenshots/18-sha256.png) -->

## 7. Image validation

Matching hashes show that the copy is exact. Validation shows that the image is also readable and holds the expected evidence. The image is added to FTK Imager through **File > Add Evidence Item > Image File**, then browsed to the evidence folder.

| Check | Result |
| --- | --- |
| Image opens in FTK Imager | `[YES / NO]` |
| `CIP-B102-Lab4-Evidence` folder present | `[YES / NO]` |
| `sharon_omowumi.txt` present | `[YES / NO]` |
| File contents match Figure 3 | `[YES / NO]` |

> **[SCREENSHOT PENDING] Figure 19. `sharon_omowumi.txt` located inside the acquired image**
> Save as `screenshots/19-file-in-image.png`

<!-- ![Evidence file inside the acquired image](screenshots/19-file-in-image.png) -->

## 8. Risks of low-level imaging tools

| Risk | Consequence | Control |
| --- | --- | --- |
| Wrong device selected | The wrong evidence is imaged | Match disk number, size and type before starting |
| Device disconnects during imaging | The image is incomplete | Use a stable connection, check the final status and repeat if it fails |
| Source is writable | Timestamps or data may change | Use a hardware write blocker in casework |
| Image saved to the source USB | Evidence is overwritten | Save to a separate disk with enough free space |
| Image not verified | Errors go unnoticed | Enable verification and compare hashes |

## 9. Reflection

`[SHARON TO WRITE, about 100 to 150 words. Consider: the failed first attempt and how it was resolved, what was hardest, and what you would do differently on a real case.]`

## 10. Conclusion

`[SHARON TO WRITE, 3 to 4 sentences, once all results are in. State whether the image was acquired, whether the hashes matched, whether the evidence file was found, and what that says about the integrity of the image.]`

## 11. Required evidence checklist

| Required evidence | Where | Status |
| --- | --- | --- |
| USB visible on the acquisition system | Figure 1 | Done |
| Evidence folder and text file | Figure 2 | Pending |
| Contents of the evidence file | Figure 3 | Pending |
| Completed acquisition information | Section 3, Figure 5 | Partly done |
| Correct source USB identification | Figures 6 to 10 | Done |
| Tool configuration and completion | Figures 11 to 15 | Partly done |
| MD5 of source and image | Figure 16 | Done (FTK Imager) |
| SHA-256 of source and image | Figure 18 | Pending |
| Proof the image contains the text file | Figure 19 | Pending |
| Final PDF report with reflection and conclusion | `[ADD LINK TO PDF]` | Pending |
