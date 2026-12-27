<p align="center">
  <img src=".github/readme-banner.svg" alt="Art And Design banner" width="100%">
</p>

Art and Design is a real drawing app prototype with a proper canvas: smoothed strokes whose width responds to pressure and speed, zoom and pan from 50 to 300 percent, and autosave with a Saving and Saved state.


![Art and Design canvas](screenshot.png)

## What it does

- Pen, pencil, marker, brush, highlighter, eraser, fill, shapes, text, stickers, a colour picker, and symmetry drawing, with up to four true layers per artwork. Each tool remembers its own colour, size, and opacity.
- Papers, colouring templates, a reference photo panel with a trace mode, and an idea generator for when the page is blank.
- A gallery with folders, search and favourites, and a Trash with 30-day auto-empty.
- PNG and JPG export at true canvas size.
- Seeded with exactly one artwork, "My First Sketch".

## Status

Working prototype, built November 2026.

## Dev log

### 27 December 2026: brush and undo hardening

Brush/undo hardening from the 26 Dec audit, fixed locally and posted today. Corrupt saves are now backed up before any seed overwrite, and saved artworks are sanitized on load (bad elements dropped, missing layers/settings defaulted, values clamped). Drawing on a hidden active layer is blocked with a clear message, and hiding the active layer switches to a visible one. Touch-cancel clears the preview, and starting a pinch commits the in-progress stroke instead of discarding it. Single-tap dots now render, and zero-size shapes are skipped.

Privacy and trust check, same day: no analytics, ads or tracking SDK and no network calls found in the app code or dependencies, artworks and settings are stored on the device only, and the one Android permission declared is READ_MEDIA_IMAGES for a reference photo you pick, with copy stating it stays on this device. Deleted artworks sit in Trash for 30 days with restore, permanent delete and Empty Trash, and Reset All Data requires typing RESET. Refund, cookie, unsubscribe and account-deletion items are not applicable: no payment, no web tracking, no marketing email and no account.

Local logic tests 12/12 pass, including 2 new sanitize and tap-dot tests, re-verified today. Phone test still pending, no on-device claim. Five lower-ranked audit items remain open, including canvas re-render performance on many strokes.

## Showcase only

This repository is a showcase. It contains no source code and no build files, and nothing here is open source. The screenshot(s) above are showcase images only. See NOTICE.md.

## Contact

Built by Yash Dashrath, Pune, India.

- Email: yashdashrath18@gmail.com
- LinkedIn: https://www.linkedin.com/in/yash-dashrath
- Yash MediaWorks: https://www.linkedin.com/company/yashmediaworks/
