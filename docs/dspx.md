[DBXtract](../README.md) · [Español](dspx-es.md) · [Illustrated guide](guide.md) · [Research](research.md)

# DBXtract 1.7 for DSPX — Beta 3

**Developed by Raúl Hussein · Astrocitas**

Extract up to four emission lines from one, two or three dual-band masters taken with a one-shot colour (OSC) camera. DSPX opens a separate monochrome Float32 document for each line. **Save the images you want to keep.**

[Install](#install) · [Upgrade from Beta 2](#upgrade-from-beta-2) · [Reuse settings](#reuse-settings) · [Coefficient editor](#coefficient-editor) · [Astrometry](#astrometry) · [NGC 281](#ngc-281)

[Download Beta 3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.3) · [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Beta 2 guide](https://github.com/rahusga/dbxtract/blob/dspx-v1.7-beta.2/docs/dspx.md) · [Beta 1 · DPL 0.3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1)

## What’s new in Beta 3

DBXtract adds a help link in the form, English and Spanish runtime messages, a short summary and a more compact technical Log. You can proceed with the selected profile when it differs from a single identified sensor. Each line can inherit a plate solution if the checks pass. **The extraction algorithm, all 17 profiles and the factory scaling factors are unchanged from Beta 2.**

## Install

**Tested and recommended** — DSPX 1.0.0 Beta 61 on Windows with DPL 0.5 and safe mode enabled. The script declares Python ≥ 3.9 and DSPX Python Library (DPL) ≥ 0.4. You need NumPy and an active licence or trial allowing new documents. Beta 3 has not been tested with DPL 0.4. Checking that at least one input is selected in the form and copying a plate solution require DPL 0.5 features.

1. Download **DBXtract-DSPX-1.7-beta.3.zip** and **SHA256SUMS.txt** from the release assets. GitHub’s automatic “Source code” archives contain the documentation site.
2. In your downloads folder, run `Get-FileHash -Algorithm SHA256 .\DBXtract-DSPX-1.7-beta.3.zip` in PowerShell. Compare all 64 characters with the checksum file. Stop if they differ.
3. Extract the entire ZIP into a new folder outside any trusted folders. Check Python and NumPy under **Edit → Preferences → Scripts**. Keep safe mode enabled.
4. Open **Scripts → Run Script File…** and select `Script/DBXtract.py` with no arguments. Check that the title reads **DBXtract 1.7 Beta 3**. If DSPX asks for approval, check the script’s SHA-256 first.

`8bc58731fea23543421b1d5dfca9af8883b24ecc5d0c62c0b86d0feeb3bd4de1`

### Upgrade from Beta 2

Close the old script and follow the steps above without overwriting Beta 2. If you run scripts directly, select the new file. Avoid **Recent Scripts** when switching versions or reviewing settings. It can repeat a run without displaying the form.

If you registered a dedicated folder, remove its entry from **Scripts → Scripts…**, add only the new **Script** folder and refresh the list. DSPX also trusts its subfolders and future changes. To return to [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2), switch folders or open the earlier file directly.

## First extraction

Open linear, demosaiced RGB views from the same sensor, either UInt16 or Float32. Samples must be finite and between 0 and 1 when they reach the script. **Register the masters to the same pixel grid** before combining them. Matching dimensions alone do not ensure alignment. Use short, distinct names.

| Field | Filter | Lines |
| --- | --- | --- |
| HO | Hα + OIII | Hα and OIII |
| SO | SII + OIII | SII and OIII |
| SH | SII + Hβ | SII and Hβ |

![NGC 281 masters in DSPX, from left to right, HO, SO and SH](../assets/dspx/masters.webp)

1. Match each master to its filter. Leave unused fields set to **None**. HO alone gives you Hα and OIII.
2. Check **Sensor**. The default is IMX 571. Leave **Use custom coefficients** off for factory values.
3. Under **Shared line method**, start with **Adaptive with scaling**. **Weighted by mean** gives more weight to the higher mean. **Average** gives both estimates equal weight.
4. Click **Run**. Read the summary and close it so DSPX can open the results. Save each view you need. DSPX may add suffixes to the names.

HO + SO combines the two OIII estimates. SO + SH combines the two SII estimates. With all three masters, both integrations use SO as the reference. HO + SH gives all four lines without integration.

## Sensor and camera

If your sensor is missing from the list, you can choose an approximate profile. Line separation may be less accurate. Check the sensor before running. The Beta 61 form does not display a live mismatch warning.

- If SO and SH identify IMX 533 and you select IMX 571, with no other sensor identified, DBXtract warns you in the Log before reading pixels and applies IMX 571 without an extra prompt. The summary identifies both profiles.
- If camera data is missing or unrecognised, check your capture equipment. If an RGB image has a Bayer tag, confirm that it has been demosaiced.
- If different masters identify different sensors or one master has conflicting sensor tags, the run stops. Check the images and their metadata.

### Coefficient editor

Choose the sensor before editing. Expand **Sensor coefficients**. The three rows are R, G and B. The columns are OIII, Hα, SII and Hβ. Only edit the response if you have a technical reason to do so. One cell can affect two lines.

- Enable **Use custom coefficients**, enter values from 0 to 1 with up to two decimal places and press Tab. When you run the script, review the views and effective changes. G/Hβ and B/Hβ are for information only. **Cancel** at the confirmation prompt stops the run before pixels are read.
- Turning editing off applies factory values even if the table still shows dimmed edits. With IMX 533, a dimmed 0.78 for R/Hα leaves the factory value of 0.80 in effect.
- Changing sensors resets all twelve cells and turns editing off. If DSPX asks, confirm replacement only if you want to discard your edits. Resetting the defaults restores the entire form.

## Reuse settings

DSPX Beta 61 manages settings through **File** in the form. Choose **Save Settings As…** to create a `.dspxscript` file. To reuse compatible Beta 2 settings, open Beta 3 first and choose **Open Settings…**. You can also choose **Keep on Workspace** and double-click the icon to reopen it. Save a file to move your settings or keep them across sessions.

**Select the images again.** The image fields reopen empty. Check the script file, sensor, method, checkbox and all twelve cells. DSPX can number workspace icons in a way that looks like a version number.

## Results and Log

The form labels remain in English. DBXtract uses the DSPX language for English or Spanish runtime messages and falls back to English. DSPX provides the controls and the Log and automatically echoes the dialogs.

- **Information** — The lines have been sent. Check the Log for inputs, settings, sources and delivery details.
- **Warning** — Review the profile, alignment or plate solution warnings before using the images.
- **Error** — Check the cause and the open views. If delivery stopped partway through, some results may already be open. Check before repeating a run.

FITS `HISTORY` cards identify the profile, sources, reference and integration method where applicable. They also record effective edits for the run and any profile mismatch. For example, `r2=0.78` denotes R/Hα. DSPX keeps a separate undo history.

## Astrometry

A WCS solution maps pixels to sky coordinates. Registration, cropping, rotation or resampling can leave a solution out of date. Check each solution after transforming the image. DBXtract does not register or plate-solve the masters.

A single-source line can inherit its master’s solution. For an integrated line, DBXtract requests a copy from SO only if both solutions pass the checks and agree. Missing or rejected solutions, unverified registration or a failed copy can leave a line without WCS. Check alignment if solutions disagree. Agreement does not guarantee absolute accuracy.

**Prefer XISF to preserve distortion models.** In a test with an earlier Beta 3 build and one HO master in DSPX Beta 61, Hα and OIII retained the full model when reopened as XISF. FITS retained only the linear TAN component. Check the solution when the result opens and again after reopening the saved file.

## NGC 281

In an earlier Beta 3 build, with three registered 2759 × 2712 masters, factory IMX 533 settings and Adaptive with scaling, all 29,929,632 Float32 samples across the four lines matched the earlier reference. With this build, the same masters and a deliberately selected IMX 571 profile, all four lines matched the reference for that profile. This checks profile selection. We do not recommend IMX 571 for an IMX 533 camera. These checks cover only the cases tested.

![NGC 281 in DSPX with Hα and SII on the top row and OIII and Hβ on the bottom row](../assets/dspx/masters_results.webp)

The ZIP includes editable source, the builder, notices and the GPL-3.0-or-later licence.
