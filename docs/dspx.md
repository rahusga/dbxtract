[DBXtract](../README.md) · [Español](dspx-es.md) · [Illustrated guide](guide.md) · [Research](research.md)

# DBXtract 1.7 for DSPX — Beta 2

**Developed by Raúl Hussein · Astrocitas**

DBXtract estimates individual emission lines from dual-band images captured with a one-shot colour camera. Start with one open master for two lines, or combine up to three masters for Hα, OIII, SII and Hβ. Each line opens as a separate monochrome Float32 document in DSPX.

[Download Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Upgrade from Beta 1](#upgrade-from-beta-1) · [Coefficient editor](#coefficient-editor) · [NGC 281](#ngc-281) · [Troubleshooting](#troubleshooting)

**New in Beta 2.** The native DPL 0.4 form lets you inspect and edit the spectral response of all 17 sensors. You can check changes before extraction and trace them in the results. The extraction formulas, factory profiles and sensor scaling factors are unchanged.

**For standard processing, leave Use custom coefficients off.** Check the master names, sensor and checkbox every time you open the form. DSPX can recall previous edits.

## Install

- **DSPX 1.0.0 Beta 59** is the first documented build with the required table and presets. Use a build providing DSPX Python Library (DPL) 0.4 or later and a licence or active trial that allows new documents. For DPL 0.3 use [Beta 1](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) with its [original instructions](https://github.com/rahusga/dbxtract/blob/2bd1ed1073e05cefb0f5a8c9065d91b61b087c84/docs/dspx.md).
- The script requires Python 3.9 or later and NumPy. Check **Edit → Preferences → Scripts** and keep **Run scripts in safe mode** enabled. DSPX supplies the `dspx` module. See [Python setup](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#setting-up-python). No Siril installation, AI assistant or build step is needed.

1. Download **DBXtract-DSPX-1.7-beta.2.zip** and **SHA256SUMS.txt** from the release assets. The automatic GitHub source archives contain the documentation site. Choose the DSPX ZIP even if you have the Siril script with the same filename.
2. On Windows, open PowerShell in the download folder and run `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.2.zip`. Compare the digest with the downloaded checksum. If it differs, stop and download a clean copy.
3. Extract the complete ZIP into a new folder you control. Keep the README, source, licence and notices with it.
4. Open **Scripts → Scripts… → Add Folder…** and select **only the extracted Script folder**. [DSPX trusts that folder](https://www.deepskycolors.com/astro/docs/tools/DSPX/main/scripts-and-python.html#our-own-script-folders), its subfolders and future changes. Keep downloads, previous versions and unrelated scripts elsewhere.
5. Refresh the panel and open **My scripts → Script → Narrowband → DBXtract 1.7 Beta 2**. Leave arguments empty. To try it once without registering a folder, use **Scripts → Run Script File…** and select `Script/DBXtract.py`. Check the file before approving it.

Expected SHA-256 of `Script/DBXtract.py`

`254cc39cc7a2b414332e28b3d6f1571d04080c5b95a8816a5ddfdd5b33e585bf`

### Upgrade from Beta 1

Close the running script. Verify Beta 2 and extract it **outside the old trusted folder**. Keep the old copy for rollback. In the Scripts panel, select the old dedicated folder and choose **Remove Folder**. Add the new **Script** folder, refresh and check that the title reads **DBXtract 1.7 Beta 2**. If you run scripts directly, simply select the new file. Avoid Recent Scripts when switching versions.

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

**Select the sensor before editing.** The initial profile is IMX 571. DSPX may remember your last choice. Missing camera information can leave a wrong selection undetected.

The 17 factory profiles are IMX 571, IMX 533, IMX 585, IMX 294, IMX 183, IMX 071, IMX 410, IMX 178, IMX 455, IMX 094, IMX 462, IMX 662, IMX 678, IMX 676, IMX 366, IMX 193 and KAF 8300.

The sensor coefficients were calculated from the manufacturers’ quantum efficiency curves.

### Coefficient editor

Expand **Sensor coefficients** to inspect the 3 × 4 table. Each row represents a colour channel. Each column represents an emission line. For example, the IMX 533 factory profile looks like this.

| Channel | OIII | Hα | SII | Hβ |
| --- | ---: | ---: | ---: | ---: |
| R | 0.04 | **0.80** | 0.71 | 0.04 |
| G | 0.92 | 0.12 | 0.13 | 0.82 |
| B | 0.50 | 0.04 | 0.06 | 0.67 |

**Edit only when you have a technical reason.** Changing one response can alter the separation of two lines. For example, in an HO master the R/Hα value affects both Hα and OIII. A valid number can still give a physically misleading result. Keep a record of your settings.

1. Select the sensor. Enable **Use custom coefficients**. Enter a value from 0 to 1 with up to two decimal places. Follow the decimal separator shown by DSPX and press Tab to finish editing.
2. Check which values apply. HO uses both the OIII and Hα columns. SO uses OIII and SII. SH uses G/OIII, B/OIII and R/Hβ. G/Hβ and B/Hβ are for reference only. The results list unused edits separately.
3. Press **Run** once. If an edit applies, check the image names, sensor and each old and new value. Choose **Use changes** only if all match. Cancelling at this point stops before pixel reading.

**To use factory values once**, clear the checkbox. The dimmed table may still show edits. **To discard edits**, change the sensor and select yours again. DPL also specifies that picking the same sensor again reloads its preset. This restores all 12 cells and switches editing off. **Reset to Defaults** resets the entire form, including the initial IMX 571 selection.

On reopening the form, DSPX can remember the sensor, checkbox and edited table. Treat this as a convenience. Keep your own record if you need to repeat a setting after a restart.

### Shared line method

HO + SO combines OIII. SO + SH combines SII. With all three inputs, each pair is integrated independently using the same method and SO as reference. With one master or HO + SH, no line is shared.

| Method | When to use it |
| --- | --- |
| **Adaptive with scaling** | Default. Start here when the two estimates differ in level or spread. Inspect the background and stars. |
| **Weighted by mean** | Gives more weight to the higher mean. A bright background can influence the result. |
| **Average** | Gives both estimates equal weight. Useful when the scales are similar. |

## Read the results

The result message lists each line, its sources and its reference. Read any warnings before closing it. **Opening pending** means the requests have been sent. Closing the message allows DSPX to open the documents.

Look for `DBXtract_HA`, `DBXtract_OIII`, `DBXtract_SII` and `DBXtract_HB` as applicable. DSPX may add suffixes to avoid duplicate names. Use screen stretch to examine faint detail while keeping the pixels linear. Save the images you need before closing them. No intermediate folder or automatic save is required. The reference identifies the source used for a line. Outputs do not inherit an astrometric solution (WCS).

![Beta 2 reports a change to R/Hα on one HO master](../assets/dspx/custom-results.png)

*Example only. The change from 0.80 to 0.78 illustrates how to check the applied value. The warning concerns missing camera information.*

Each output records the edits applied across the run in its FITS `HISTORY` metadata. For example, `r2=0.78` means red, column 2 (Hα). Column numbers run from 1 to 4 in table order. These entries are separate from the undo history of an open view.

## NGC 281

![Results for NGC 281 with IMX 533, four lines and both integrations referenced to SO](../assets/dspx/results.png)

*Earlier factory run on DSPX Beta 52. HO had no camera tag. SO and SH retained Bayer tags after demosaicing. The four output views opened after the message closed.*

Three registered **2759 × 2712** masters, HO, SO and SH, were processed with the **IMX 533** factory profile and **Adaptive with scaling**.

| Line | Inputs | Reference | Identical Float32 values |
| --- | --- | --- | ---: |
| Hα | HO | HO | 7,482,408 |
| OIII | HO + SO | SO | 7,482,408 |
| SII | SO + SH | SO | 7,482,408 |
| Hβ | SH | SH | 7,482,408 |

**All 29,929,632 Float32 samples matched the earlier DSPX result bit for bit.** The earlier planes had matched Siril Beta 3. All samples were finite. The comparison used the linear pixel planes in the same row order. FITS headers can differ.

![NGC 281 in DSPX with Hα and SII on the top row and OIII and Hβ on the bottom row](../assets/dspx/masters_results.webp)

*DSPX displays Hα and SII on the top row and OIII and Hβ on the bottom row. The screen stretch reveals faint structures. The comparison used the original linear values.*

### What was tested

Beta 2 ran in safe mode on Windows with DSPX 1.0.0 Beta 59 and DPL 0.4. Alongside the factory comparison above, a single change to R/Hα on a synthetic HO master with IMX 533 gave the predicted Hα and OIII values. These checks cover those configurations only. They do not establish physical accuracy or certify other sensors, edits, input combinations, methods, host builds or operating systems.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Unexpected edit or name | Cancel the confirmation. Open the normal form and select the masters and sensor again. |
| Invalid divisor | The selected values cannot be used together. Restore the factory profile and review your changes. |
| Missing view or invalid input | Reopen the form and choose distinct RGB UInt16 or Float32 masters. Pixel values supplied to the script must be finite and in [0, 1]. Check dimensions and registration. |
| Sensor mismatch | A recognised conflict stops the run. Check the camera and profile. If the camera is unknown or missing, verify it independently. |
| Bayer information in RGB | Check that demosaicing is complete. A historical tag can survive conversion to RGB. Do not select a raw CFA image. |
| Memory warning | Close unrelated images or use a smaller common crop. The tested DPL allows up to 64 script-owned images totalling 4 GiB and 64 submitted images totalling 4 GiB per run. Copies and temporary arrays also need RAM. The estimate cannot guarantee the actual peak. |
| Missing output after an interruption | Close the results message, inspect the Log, licence and open views before retrying. Some documents may have arrived. |
| Coordinates missing | Solve the output separately if you need WCS. |

## Roll back or remove

Close the script. Remove the dedicated folder from the panel and refresh. Files remain on disk. To roll back, add the saved Beta 1 **Script** folder and refresh. A one-off run needs no folder removal. Recent entries and approvals may remain.

The ZIP includes the editable source, a builder, notices and the GPL-3.0-or-later licence text. For support, include the DSPX version, operating system, sensor, edited cells, filter pairs, method and exact message. Remove personal paths and private image data.
