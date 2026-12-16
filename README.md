# Gel Studio

[**Open Gel Studio**](https://soonwoohong.github.io/gel-studio/) to turn a color protein gel scan into a grayscale display copy. Use **Try a simulated gel** to explore the editor without opening a file.

## Quick start

1. Drop a gel image in the window or choose a file.
2. Open **Crop** to check the full frame. Confirm that the ladder, outer lanes and faint bands are included.
3. Use **Compare** to check the suggested channel and contrast against the scan. **Show clipping** marks values outside the selected range in the preview only.
4. If needed, choose **Auto** under **Rotation** or draw a line along a band or lane. **Even background** is optional and starts off.
5. Click **Save PNG** for an 8-bit display copy. Open the arrow menu for **Save TIFF** at the original sample depth or to save JSON settings.

Look in your browser’s **Downloads** list or the folder you chose when saving. A file named `scan.tif` produces `scan_gel.png`, `scan_gel.tif` or `scan_gel.json`.

## Privacy and reproducibility

The editor processes images locally in the browser. It does not send images, filenames or settings to GitHub. The built-in example is simulated. The TIFF description and JSON settings include the original filename, so review them before sharing.

Keep the original acquisition for quantitative analysis. For comparable scans, **Keep settings for next gel** reuses the channel, contrast limits and background controls. Review the crop and rotation for each scan. To restore a previous setup, open the original scan and load the saved JSON file.

## File support

- Single-page, strip-based 8-bit or 16-bit unsigned grayscale and RGB TIFFs, up to 32 megapixels. TIFF export retains the sample depth.
- 8-bit PNG, JPEG and WebP images. Use TIFF for 16-bit data.

## Offline use

Download [index.html](https://github.com/soonwoohong/gel-studio/raw/refs/heads/main/index.html) and open it in a modern browser. The editor requires no installation, server or build step.
