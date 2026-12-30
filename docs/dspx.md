[DBXtract](../README.md) · [Español](dspx-es.md) · [Illustrated guide](guide.md) · [Research](research.md)

# DBXtract 1.7 for DSPX — Beta 1

**Developed by Raúl Hussein · Astrocitas**

DBXtract estimates individual emission lines from dual-band images captured with a one-shot colour camera. Start with one open master for two lines, or combine up to three masters for Hα, OIII, SII and Hβ. Each line opens as a separate monochrome Float32 document in DSPX.

[Download Beta 1](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) · [Choose your masters](#choose-your-masters) · [NGC 281](#ngc-281) · [Troubleshooting](#troubleshooting)

## Install

You need DSPX with a licence or active trial that allows new image documents. The script declares Python 3.9 or later and DSPX Python Library (DPL) 0.3 or later. In **Edit → Preferences → Scripts**, check that Python and NumPy are ready and keep **Run scripts in safe mode** enabled. DSPX supplies the `dspx` module. See [Python setup](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#setting-up-python).

1. Download **DBXtract-DSPX-1.7-beta.1.zip** and **SHA256SUMS.txt** from the release assets. The automatic GitHub source archives contain the documentation site. Choose the DSPX ZIP even if you have the Siril script with the same filename.
2. On Windows, open PowerShell in the download folder and run `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.1.zip`. Compare the digest with the downloaded checksum. If it differs, stop and download a clean copy.
3. Extract the complete ZIP into a new folder you control. Keep the README, source, licence and notices with it.
4. Open **Scripts → Scripts… → Add Folder…** and select **only the extracted Script folder**. [DSPX trusts that folder](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#our-own-script-folders), its subfolders and future changes. Keep downloads, previous versions and unrelated scripts elsewhere.
5. Refresh the panel and open **My scripts → Script → Narrowband → DBXtract 1.7**. Leave arguments empty. To try it once without registering a folder, use **Scripts → Run Script File…** and select `Script/DBXtract.py`. Check the file before approving it.

## Choose your masters

Open **linear, demosaiced RGB** masters from the same sensor. Use distinct view names. Register multiple masters to the same pixel grid before extraction, including HO + SH. Matching dimensions do not guarantee registration.

![NGC 281 masters in DSPX, from left to right, HO, SO and SH](../assets/dspx/masters.webp)

*Left to right, HO, SO and SH. Assign each view by the filter used for that master.*

| Field | Filter pair | What it contributes |
| --- | --- | --- |
| HO | Hα + OIII | Hα and an OIII estimate |
| SO | SII + OIII | SII and OIII estimates |
| SH | SII + Hβ | An SII estimate and Hβ |

Open the **normal form**, check the three names and leave unused fields empty. Recent Scripts can skip the form. A saved name may now refer to another image, or a missing optional view may look like an empty selection. If in doubt, reset the form and reselect the masters.

### Sensor

**Check Sensor (factory profile) every time.** The initial profile is IMX 571. DSPX may remember your last choice. Missing camera information can leave a wrong selection undetected.

The 17 factory profiles are IMX 571, IMX 533, IMX 585, IMX 294, IMX 183, IMX 071, IMX 410, IMX 178, IMX 455, IMX 094, IMX 462, IMX 662, IMX 678, IMX 676, IMX 366, IMX 193 and KAF 8300.

The sensor coefficients were calculated from quantum efficiency (QE) curves published by the sensor manufacturers. Manual editing is unavailable in this beta.

### Shared line method

HO + SO combines OIII. SO + SH combines SII. With all three inputs, each pair is integrated independently using the same method and SO as reference. With one master or HO + SH, no line is shared.

| Method | When to use it |
| --- | --- |
| **Adaptive with scaling** | Default. Start here when the two estimates differ in level or spread. Inspect the background and stars. |
| **Weighted by mean** | Gives more weight to the higher mean. A bright background can influence the result. |
| **Average** | Gives both estimates equal weight. Useful when the scales are similar. |

## Read the results

Check the selections and press **Run** once. The result message lists each line, its sources and its reference. Read any warnings before closing it. **Opening pending** means the requests have been sent. Closing the message allows DSPX to open the documents.

Look for `DBXtract_HA`, `DBXtract_OIII`, `DBXtract_SII` and `DBXtract_HB` as applicable. DSPX may add suffixes to avoid duplicate names. Use screen stretch to examine faint detail while keeping the pixels linear. Save the images you need before closing them. No intermediate folder or automatic save is required. The reference identifies the source used for a line. Outputs do not inherit an astrometric solution (WCS).

## NGC 281

![Results for NGC 281 with IMX 533, four lines and both integrations referenced to SO](../assets/dspx/results.png)

*The Pacman Nebula test in DSPX Beta 52. HO had no camera tag. SO and SH retained Bayer tags after demosaicing. The four output views opened after the message closed.*

Three registered **2759 × 2712** masters, HO, SO and SH, were processed with the **IMX 533** factory profile and **Adaptive with scaling**.

| Line | Inputs | Reference | Identical Float32 values |
| --- | --- | --- | ---: |
| Hα | HO | HO | 7,482,408 |
| OIII | HO + SO | SO | 7,482,408 |
| SII | SO + SH | SO | 7,482,408 |
| Hβ | SH | SH | 7,482,408 |

**All 29,929,632 values matched Siril Beta 3 bit for bit.** There were zero differences and zero non-finite values. The comparison used the linear pixel planes in the same row order, without a numerical tolerance. The FITS headers differed.

![NGC 281 in DSPX with Hα and SII on the top row and OIII and Hβ on the bottom row](../assets/dspx/masters_results.webp)

*DSPX displays Hα and SII on the top row and OIII and Hβ on the bottom row. The screen stretch reveals faint structures. The comparison used the original linear values.*

This establishes reproducibility between these two implementations for this input and configuration. It does not measure physical accuracy or establish equivalence for other targets, sensors, methods, host versions or operating systems.

The tested environment was Windows x64, DSPX 1.0.0 Beta 52, DPL 0.3, Python 3.12.15 and NumPy 2.5.4. The only subsequent script change added the visible author credit. The release archive was checked offline.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Missing view or invalid input | Reopen the form and choose distinct RGB UInt16 or Float32 masters. Pixel values supplied to the script must be finite and in [0, 1]. Check dimensions and registration. |
| Sensor mismatch | A recognised conflict stops the run. Check the camera and profile. If the camera is unknown or missing, verify it independently. |
| Bayer information in RGB | Check that demosaicing is complete. A historical tag can survive conversion to RGB. Do not select a raw CFA image. |
| Memory warning | Close unrelated images or use a smaller common crop. The tested DPL allows up to 64 script-owned images totalling 4 GiB and 64 submitted images totalling 4 GiB per run. Copies and temporary arrays also need RAM. The estimate cannot guarantee the actual peak. |
| Missing output after an interruption | Close the results message, inspect the Log, licence and open views before retrying. Some documents may have arrived. |
| Coordinates missing | Solve the output separately if you need WCS. |

## Update or remove

Close the running script. For an update, verify the new ZIP and unpack it separately. Select the old dedicated folder in the panel, choose **Remove Folder**, add the new **Script** folder and refresh. For removal, omit the new folder. The files remain on disk. Keep them for rollback or delete your copy if no longer needed.

The ZIP includes the editable source, a builder, notices and the GPL-3.0-or-later licence text. For support, include the DSPX version, operating system, sensor, filter pairs, method and exact message. Remove personal paths and private image data.
