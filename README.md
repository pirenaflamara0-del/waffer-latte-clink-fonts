<p align="center">
  <img src="README-assets/clink-icon.png" width="96" alt="Clink app icon">
</p>

<h1 align="center">Waffer Latte EH fonts for Clink</h1>

<p align="center">A single-font repository for Clink, maintained by Kazzaeo.</p>

This repository provides **Waffer Latte EH Font Day Sunday** for use in Clink custom keyboard themes. The font binary is distributed under the SIL Open Font License 1.1 (OFL-1.1). The manifest records the embedded PostScript name and a SHA-256 checksum so Clink can verify the downloaded file before installing it.

## Included font

- **Name:** Waffer Latte EH Font Day Sunday
- **File:** `WafferLatteEH.FontDaySunday.ttf`
- **PostScript name:** `WafferLatteEH.FDS`
- **License:** SIL Open Font License 1.1
- **Copyright:** © 2026 Kazzaeo

This repository intentionally contains only this font.

## Add this repository to Clink

After the GitHub Actions release workflow publishes the first release, open **General → Repositories** in Clink and add:

```text
pirenaflamara0-del/waffer-latte-clink-fonts
```

Then open **Customize → Look**, go to the theme editor's **Typography** section, and install the font. Clink verifies the manifest checksum and the embedded PostScript name before making the font available to custom themes.

## Updating the font

Replace the font file only when publishing a new version, update the metadata in `tools/build-manifest.py` if its identity or attribution changes, then run:

```bash
python3 tools/build-manifest.py
python3 tools/validate-manifest.py
```

Commit the font, license, builder, and generated manifest together and push to `main`. The included GitHub Actions workflow validates the repository and publishes the assets to the GitHub Release. Do not hand-edit the generated checksum, byte count, content-addressed release tag, or asset URL.

## License

The font is licensed under the SIL Open Font License, Version 1.1. See [Fonts/OFL.txt](Fonts/OFL.txt) for the complete license text and copyright notice.
