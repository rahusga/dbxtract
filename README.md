![DBXtract · Astrocitas](assets/dbxtract.svg)

[Español](docs/es.md) · [Development and research](docs/research.md) · [Releases](https://github.com/rahusga/dbxtract/releases)

# DBXtract

DBXtract estimates individual emission lines from dual-band images captured with a one-shot colour (OSC) camera. Use the resulting monochrome images to build a colour palette or process a faint line separately.

**[Illustrated guide · NGC 281](docs/guide.md)** · [Hβ and HSBO gallery](docs/guide.md#hsbo) · [Guía en español](docs/guia.md)

| SHO | SBO | HSBO · L = Hα |
| --- | --- | --- |
| ![NGC 281 · SHO](assets/ngc281/sho.jpg) | ![NGC 281 · SBO](assets/ngc281/sbo.jpg) | ![NGC 281 · HSBO](assets/ngc281/hsbo.jpg) |

[NGC 281 · Compare five palettes](docs/guide.md#hsbo)

## Choose your platform

| Platform | Status | Where to start |
| --- | --- | --- |
| **PixInsight** | [1.7.1](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1) | [Download and install](https://github.com/rahusga/dbxtract/releases/tag/pixinsight-v1.7.1) · [PixInsight reference](https://suite.astrocitas.com/DBXtract.html) |
| **Siril** | [1.7](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7) | [Direct download](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7) · [Compare with catalogue version 1.0.1](docs/siril.md) |
| **DSPX** | [1.7 · Beta 3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.3) · Tested with Beta 61 / DPL 0.5 | [Install or upgrade](docs/dspx.md) · [Reuse settings](docs/dspx.md#reuse-settings) · [Beta 2](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.2) · [Beta 1 · DPL 0.3](https://github.com/rahusga/dbxtract/releases/tag/dspx-v1.7-beta.1) |
| **Standalone** | Planned | No download yet |

Each platform has its own release schedule. Check the platform name as well as the version before downloading.

## What can I extract?

For example, if you have **Hα + OIII** and **SII + OIII** data, you can obtain the three channels for an SHO image. Both filters record OIII. In 1.7 you can combine those two estimates into a single OIII image.

| Filter pair | Label | Available lines in 1.7 |
| --- | --- | --- |
| Hydrogen alpha + oxygen | HO | Hα and OIII |
| Sulfur + oxygen | SO | SII and OIII |
| Sulfur + hydrogen beta | SH | SII and Hβ |

Start with linear, demosaiced RGB masters. If you combine filters, align the masters to the same pixel grid first. Select the sensor that recorded the images.

The sensor coefficients were calculated from quantum efficiency (QE) curves published by the sensor manufacturers.

## Support

Created and maintained by **Raúl Hussein · [Astrocitas](https://www.youtube.com/@astrocitas)**. When reporting a problem, include the platform, operating system, software versions, camera sensor and filter pair. Remove personal paths from logs.

See the licence and notices supplied with each edition.
