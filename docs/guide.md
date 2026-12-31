[DBXtract](../README.md) · [Español](guia.md) · [Siril](siril.md) · [DSPX](dspx.md) · [Research](research.md)

# NGC 281 · From dual-band masters to HSBO

**DBXtract 1.7 · Raúl Hussein · Astrocitas**

What changes when you use Hα as luminance? Switch between SBO and HSBO and look at the upper rim and dark lane of NGC 281. Hβ occupies the green channel in both images. Below, compare the extracted Hβ signal with a monochrome camera exposure.

![NGC 281 in the HSBO palette](../assets/ngc281/hsbo.jpg)

*NGC 281 · HSBO. The original PixInsight window is labelled HaSBO. H stands for Hα and B stands for Hβ.*

[Filter pairs](#filters) · [Prepare the masters](#preparation) · [Extract the lines](#extraction) · [Check Hβ](#hβ) · [Compare palettes](#hsbo)

## Filters

A one-shot colour camera records three RGB channels. Each dual-band filter passes two spectral regions, and one emission line can contribute to several colour channels. Treating the blue camera channel as Hβ can therefore include other signals. DBXtract estimates each line from the master and the selected sensor profile.

The sensor coefficients were calculated from quantum efficiency (QE) curves published by the sensor manufacturers.

![NGC 281 masters, from left to right HO, SO and SH](../assets/ngc281/masters.jpg)

*From left to right, HO (Hα + OIII), SO (SII + OIII) and SH (SII + Hβ). The earlier guide also uses SHb for the last pair.*

| Available masters | Monochrome outputs | Lines with two estimates |
| --- | --- | --- |
| HO | Hα, OIII | None |
| SO | SII, OIII | None |
| SH | SII, Hβ | None |
| HO + SO | Hα, SII, OIII | OIII |
| **HO + SH** | **Hα, SII, Hβ, OIII** | **None** |
| SO + SH | SII, Hβ, OIII | SII |
| HO + SO + SH | Hα, SII, Hβ, OIII | OIII and SII |

**Already have HO and want to try HSBO?** Add SH to obtain all four lines. A third master, SO, gives you a second estimate of both OIII and SII. Inspect the quality of those estimates before deciding whether to include it.

![The HO and SH views side by side](../assets/ngc281/ho-sh.jpg)

*HO and SH also let you compare Hα with Hβ. With SO and SH you can make an SBO image, but you will still need Hα for the four-line composite.*

## Preparation

1. Calibrate, demosaic and integrate each filter separately. Keep the RGB masters linear. Use a display stretch for inspection.
2. Register all masters to the same pixel grid. Blink between them at high magnification, checking small stars near the centre and corners. Correct any displacement before extraction.
3. Check orientation, crop, dimensions, units and sensor. Equal dimensions alone cannot establish alignment.
4. If you need to adjust the background, compare equivalent patches clear of nebulosity. Avoid clipping the shadows before extracting a faint line.

## Extraction

### PixInsight 1.7.1

Open the RGB views and select **Camera Sensor**. Assign each view to its filter pair. For the three-master workflow, select HO, SO and SH. Leave unused inputs empty.

Start with the factory profile. **Customize formula** lets you edit profile values. For a palette comparison, keep those values fixed and change the colour assignments after extraction. For shared lines, choose an **Integration Method**. Click **Extract** and identify the monochrome views before combining them.

### Siril 1.7

[DBXtract 1.7 for Siril](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7)

The 1.0.1 edition in the Siril catalogue uses a different workflow. For 1.7, save your FITS or XISF masters first. Each session starts with IMX 571. Choose the actual sensor and load the files. If a master identifies a different sensor, correct the profile without selecting the file again. Coefficients are read-only.

Confirm linearity and units, choose **Destination** and open **Review extraction**. Changing only the destination keeps the confirmation. Review the registration and WCS warnings. The numbered output folder contains one Float32 FITS file per line without inherited WCS. **Close** leaves the current view in place. **Open in Siril** may replace it after confirmation.

### DSPX 1.7 · Beta 2

Open the registered RGB masters in DSPX. In the [DBXtract form](dspx.md), check the view names and sensor. For NGC 281 we used IMX 533, **Use custom coefficients** off, Adaptive with scaling and SO as reference for both integrations. Close the results message to open the unsaved monochrome documents. See the [coefficient editor](dspx.md#coefficient-editor) and the [four-plane comparison](dspx.md#ngc-281).

### Integrating shared lines

| Method | When to try it | What to check |
| --- | --- | --- |
| Adaptive with scaling | The two estimates have different means or spreads | Inspect background and stars after scaling. |
| Weighted by mean | The difference in means reflects useful signal | A bright background can raise the weight. The PixInsight label SNR-weighted uses means as a proxy. |
| Average | A baseline for images on similar scales | Each image contributes half. |
| Minimum and maximum · PixInsight | Explore local differences | These pick the lower or higher value at each pixel. Noise and defects can also be selected. |

With all three masters, the same method applies to OIII and SII. Hβ comes from SH and Hα from HO. If Hβ appears to change with the integration method, compare the monochrome views with identical display settings first.

## Hβ

![NGC 281 with Hα and SII above OIII and Hβ](../assets/ngc281/lines.jpg)

*Top row, Hα and SII. Bottom row, OIII and Hβ. Look for the silhouette of the dust lane and small knots inside the nebula. Screen brightness also depends on the display stretch.*

### Hβ from a colour camera compared with monochrome Hβ

In all five screenshots, the **left** image shows Hβ extracted by DBXtract from a colour camera’s SII + Hβ master (_HB). The **right** image shows Hβ captured with a monochrome camera (Hbeta.xisf).

![Field at 1:3 scale. Extracted OSC Hβ on the left and monochrome Hβ on the right](../assets/ngc281/hb-check.jpg)

*Full field at 1:3 in PixInsight. Compare the outline of the nebula and exclude the black upper-left corner of the right image.*

### Four details at 1:1

Open each screenshot at full size. Trace the same structure on both sides, starting with the edge of a dark region and then looking at fainter areas. Check the background and stellar halos.

| Detail 1 · OSC / mono | Detail 2 · OSC / mono |
| --- | --- |
| ![Detail 1](../assets/ngc281/hb-check-2.jpg) | ![Detail 2](../assets/ngc281/hb-check-3.jpg) |
| ![Detail 3](../assets/ngc281/hb-check-4.jpg) | ![Detail 4](../assets/ngc281/hb-check-5.jpg) |

This is a visual comparison. Acquisition and display stretches affect apparent brightness and noise. Quantifying differences would require linear data on a common scale and the acquisition conditions for both images.

## HSBO

### Hα luminance over an SBO colour image

Raúl Hussein created the HaSBO image of NGC 281 with **LRGBCombination** in PixInsight. DBXtract provides the four monochrome images. Colour composition is a separate step.

| Luminance | Red | Green | Blue |
| --- | --- | --- | --- |
| Hα | SII | Hβ | OIII |

1. Assign SII to red, Hβ to green and OIII to blue to create the **SBO** colour image.
2. Keep a copy of SBO for comparison. Check that Hα and SBO share the same framing and registration.
3. In **LRGBCombination**, enable only L and select the Hα view. Leave R, G and B disabled to use the target image’s colour.
4. Apply the process to the copy of SBO. Compare the contrast of the dust lane and detail in the upper arc with the original.

| SBO · colour base | HSBO · Hα luminance |
| --- | --- |
| ![SBO](../assets/ngc281/sbo.jpg) | ![HSBO](../assets/ngc281/hsbo.jpg) |

Hα supplies luminance while Hβ stays in green. This recipe records the original channel assignment. Luminance settings, saturation and subsequent processing can change the final appearance.

### Other palettes

| SHO | HBO | SHB |
| --- | --- | --- |
| ![SHO](../assets/ngc281/sho.jpg) | ![HBO](../assets/ngc281/hbo.jpg) | ![SHB](../assets/ngc281/shb.jpg) |

To isolate the effect of Hβ on colour, start with SHO and replace only Hα in green with Hβ. Keep SII in red, OIII in blue and the same stretch. This produces SBO before applying luminance.

## Further reading

- [Earlier PixInsight reference](https://suite.astrocitas.com/DBXtract.html)
- [DBXtract 1.5 video by Astrocitas, in Spanish](https://youtu.be/BrcsTmowvdg)
- [DBXtract 1.7.1 for PixInsight](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1)

*The images are historical PixInsight examples of NGC 281. The controls described here are for 1.7. The images have not been re-extracted or recoloured for this guide.*
