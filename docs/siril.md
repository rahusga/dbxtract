[DBXtract](../README.md) · [Español](es.md)

# DBXtract for Siril

## Direct download · 1.7

Download **DBXtract.py** from the [Siril release](https://github.com/rahusga/dbxtract/releases/tag/siril-v1.7). Keep its filename and place it in a separate local scripts directory configured in Siril. Refresh the scripts menu and check the version before use. The release includes a separate source ZIP with documentation.

Version 1.7 works with saved FITS or XISF masters. If you use the active view in 1.0.1, save the linear RGB master first. Keep a copy of your work before opening an output in Siril.

1. Choose your sensor. Each session starts with IMX 571.
2. Select one master for each filter pair you have. Register the masters before combining them.
3. Confirm linearity and units. You can change the output folder without losing this confirmation.
4. Review the sensor, registration and outputs. The script writes a new numbered folder of monochrome Float32 FITS files.

Earlier builds were tested interactively on Windows. The released build has been checked offline. Linux and macOS remain experimental.

## Siril catalogue · 1.0.1

In Siril, open **Scripts → Get Scripts**, select DBXtract under **Processing** and apply the change. Open **Scripts → Python Scripts → Processing → DBXtract.py** and check the version in the window.
