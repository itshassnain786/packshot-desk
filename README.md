# Packshot Desk

Prepare a folder of product photos for listings and social posts in one batch. The visual editor works locally in a browser. The native command-line tool runs without a browser and can be used in build scripts.

![Three sample product photos with a square crop and portrait export preset](docs/editor.png)

## Start in a minute

1. Download this repository using **Code → Download ZIP** and extract it.
2. Open **docs/index.html** in a recent Chrome or Edge browser. You can also open the portable HTML from a release. No account, installer or server is needed.
3. Try **Export ZIP**. The three illustrated sample photos create six files in two folders and a CSV report.
4. Select **Add photos**. Your first successful import replaces the samples. Pick one or more output sizes and click a tab under the canvas to check each size.
5. Choose **Fit** for the whole item with padding, or **Fill** for an edge-to-edge crop. In Fill mode, drag each image to reframe it. For keyboard adjustments, focus the preview and press an arrow key. Hold Shift for larger steps.
6. Use **Save preview** to download the selected output at full resolution, or **Export ZIP** for the whole batch.

### A practical catalog recipe

For a shop with 12 photos, select Square and Story. Set JPG quality to 88 and choose a 200 KB target. In **Watermark & names**, add a short shop name and a product prefix. Check both previews, then export. Expect 24 images. Check the last column in the CSV before uploading. Save settings to reuse the same choices tomorrow.

## Visual editor

- JPG, PNG and static WebP input. JPG, PNG and browser-supported WebP output.
- Square 1080 × 1080, portrait 1080 × 1350, story 1080 × 1920, store 2000 × 2000 and one custom size. Select up to five outputs at once.
- Per-photo rotation, mirroring, zoom and pan. Fit mode keeps padding and background consistent across the batch. Use PNG or WebP to keep transparency.
- Text watermark with corner, colour and opacity controls. Unicode names are supported. Each filename starts with the photo number so duplicate input names stay distinct.
- Optional JPG and WebP size targets. The encoder searches from your selected quality down to 35%. It keeps the requested dimensions and flags oversized results instead of promising every file will fit.
- Outputs are grouped by size inside the ZIP. The UTF-8 CSV lists dimensions, encoded byte counts, quality and target misses.
- Settings files contain shared options including your prefix and watermark. Images and individual crop positions stay out of the settings file.

## Windows edition

The Windows x64 package includes two executables and the same standalone HTML. The optional **Packshot-Desk.exe** launcher copies its embedded HTML to the current user's local cache and opens it in the default browser. It does not run a web server. The program called **packshot.exe** is the independent native batch processor. Both executables are unsigned. The portable HTML can be opened without running any executable.

## Native command line

For Windows PowerShell, place your photos in a folder named photos and run this inside the extracted Windows package.

```powershell
.\packshot.exe -in ".\photos" -out ".\catalog" -sizes 1080x1080,1080x1920 -mode fit -pad 5 -quality 88 -kb 200
```

For Linux and macOS, build with Go and run the binary.

```sh
go build -o packshot ./cmd/packshot
./packshot -in ./photos -out ./catalog -sizes 1080x1350 -mode fill
```

The output folder must be new and its parent must already exist. No source files are overwritten. The CLI reads the top level of the source directory in filename order. It skips symlinks and unrelated extensions. Unreadable images and missed targets are reported. A nonzero exit status means the run needs attention, even if some outputs were saved.

| Flag | Behaviour |
| --- | --- |
| -in, -out | Required source directory and new destination directory |
| -sizes | One to ten distinct WxH values separated by commas, from 64 to 4096 per side |
| -mode | fit or fill. Fill uses a centre crop |
| -pad | Fit padding per side in percent, from 0 to 30 |
| -format | jpg or png on white. PNG reports quality as 0 in the CSV |
| -quality | JPEG quality ceiling, 35 to 100. Default 88 |
| -kb | Optional JPEG target in decimal KB. Default 0 disables the target |

The CLI uses Go encoders and Lanczos resampling. Browser output can differ in colour, byte size and rounding. For manual framing, watermarks, custom backgrounds, presets and WebP output, use the editor.

## Limits and privacy

The editor sends no photos to a server. It uses local browser APIs and makes no external requests. Closing or refreshing the tab clears the working set. Export before closing. Originals are untouched. Re-encoding can change colour profiles or metadata. Animated files, RAW and HEIC are outside the supported workflow.

The editor accepts up to 50 images, 32 MB each, 36 megapixels each and 300 MB total input. The maximum combined output payload is 350 MB. A browser or device may run out of memory below these limits, especially with large PNGs. Try smaller batches. The CLI processes one input at a time and has the same per-image limits.

## Build, test and contribute

- Read [CONTRIBUTING.md](CONTRIBUTING.md) for tests and reproducible build steps.
- Use the [five-minute test guide](TESTING.md) for a first run.
- See [CHANGELOG.md](CHANGELOG.md) for release notes.
- Original code and procedural sample art are available under the [MIT license](LICENSE). The [third-party notices](THIRD-PARTY-NOTICES.txt) accompany the Windows binaries.
