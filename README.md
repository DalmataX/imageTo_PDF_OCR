# ImageToPDF OCR

Windows desktop app for two jobs:

- Convert one or more images into a single PDF
- Extract plain text with OCR from images and PDFs

## Files In This Repo

- `ImageToPDF.exe`

## Requirements

- Windows 10 or Windows 11
- No separate Python, Tesseract, or installer required

## How To Run

1. Download or clone this repository.
2. Open the repo folder.
3. Double-click `ImageToPDF.exe`.
4. If Windows SmartScreen shows a warning, click `More info` and then `Run anyway`.

Note: the app is packaged as a single large executable, so the first launch can take a little longer while Windows unpacks the runtime.

## Convert Images To PDF

1. Click `Add Files` or `Add Folder`.
2. Queue the images in the order you want.
3. Use `Move Up`, `Move Down`, or `Remove Selected` if needed.
4. Click `Convert to PDF`.
5. Choose where to save the output PDF.

Supported image formats:

- `.jpg`
- `.jpeg`
- `.png`
- `.gif`
- `.svg`
- `.bmp`
- `.webp`
- `.tif`
- `.tiff`

## Extract Text With OCR

1. Add image files with `Add Files` or `Add Folder`.
2. If you also want to OCR PDFs, enable `Allow PDF input for OCR`.
3. Click `Extract Plain Text`.
4. Choose where to save the output `.txt` file.

OCR output also creates:

- a sibling `.ocr-debug.txt` report
- a sibling `_ocr_pages` folder with raw per-page text

PDF files are accepted only for text extraction. They cannot be merged into the exported PDF.

## OCR Languages Included

- English
- Italian
- Spanish
- German
- French
- Bulgarian

Automatic page orientation detection is also bundled.

## Maintainer Note

`ImageToPDF.exe` is tracked with Git LFS because GitHub rejects normal Git pushes for files larger than 100 MiB. If you create a new clone for publishing, run:

```powershell
git lfs install
```

SHA-256:

`D35AF60CC83613DD0578D94994404C203402E85A27756E7A18290B0BE9977B40`
