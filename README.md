# Renewal Token Printer — Ritwik Office

A static web app for printing thermal receipt tokens via a USB POS printer.  
Designed for GitHub Pages deployment — no server required.

---

## How it works

| Step | What happens |
|------|--------------|
| 1 | User fills in the form (token number, name, type, date/time, seat) |
| 2 | A live preview of the printed token is shown on the right |
| 3 | Clicking **Print Token** sends ESC/POS commands directly to the USB printer |
| 4 | On the **first use**, a USB device picker appears — select your printer once |
| 5 | Every subsequent print is **completely silent** (no dialog, no popups) |

The **Dialog** button is a fallback that opens the browser's normal print dialog — useful if WebUSB doesn't work for a specific printer.

---

## Deploying to GitHub Pages

1. Create a new repository on GitHub (or use an existing one).
2. Push these files to the repo root:
   ```
   index.html
   logo-black.svg
   README.md
   ```
3. Go to **Settings → Pages**, set Source to **Deploy from a branch**, select `main` / `root`.
4. GitHub will give you a URL like `https://<username>.github.io/<repo>/`.

> **Important:** GitHub Pages serves over HTTPS, which is required for WebUSB to work.  
> Do **not** test from a `file://` URL — silent printing will not work locally.

---

## End-user setup (one-time per PC)

1. Open the GitHub Pages URL in **Chrome** or **Edge**.
2. Make sure the POS printer is connected via USB and powered on.
3. Fill in the token details and click **Print Token**.
4. A USB device picker will appear — select the printer from the list.
5. The token prints. Future prints on the same PC are silent (no picker again).

To switch to a different printer, click **Change printer** (appears after first connection).

---

## Printer compatibility

| Requirement | Detail |
|-------------|--------|
| Connection | USB only |
| Protocol | ESC/POS (supported by Epson, Xprinter, Star, and most generic thermal printers) |
| Paper width | **80 mm recommended** (the design is optimised for 80 mm) |
| Browser | Chrome 61+ or Edge 79+ (WebUSB required for silent print) |

> 58 mm paper will work but wide text (e.g. the date at large size) may wrap to a second line.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Printer not shown in USB picker | Unplug and replug the USB cable, then try again |
| "No writable endpoint" error | Try a different USB port; some hubs block access |
| Dialog opens instead of silent print | Use Chrome/Edge; Firefox does not support WebUSB |
| Logo does not print | The SVG-to-bitmap conversion requires HTTPS — make sure you're on the GitHub Pages URL |
| Text overflows on paper | Switch to 80 mm thermal paper |
