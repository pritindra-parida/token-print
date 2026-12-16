# Renewal Token Printer — Ritwik Office

A static web app that prints a **3 in × 4 in** renewal token on a USB thermal (POS) printer.
No server needed — deploy it on GitHub Pages.

Files to upload: `index.html`, `logo-black.svg`, `README.md`

---

## How printing works

| Method | What it does | When to use |
|--------|--------------|-------------|
| **Browser print** (default) | Calls `window.print()` through the normal Windows printer driver. With Chrome/Edge started with `--kiosk-printing` it prints **with no dialog**. | Always. Works with any printer model. |
| **Direct USB** (advanced) | Sends ESC/POS bytes straight to the printer over WebUSB. | Only if the printer uses a WinUSB driver. |

> **Why Direct USB usually fails on Windows:** the standard USB printer driver (`usbprint.sys`)
> owns the printer, and the browser is not allowed to take it over — you get "Access denied".
> `--kiosk-printing` only affects `window.print()`, so it does not help Direct USB.
> Use Browser print.

---

## One-time setup on each PC (silent printing)

1. **Make the POS printer the Windows default printer**
   Settings → Bluetooth & devices → Printers & scanners → turn off
   *Let Windows manage my default printer* → select the POS printer → *Set as default*.
   (`--kiosk-printing` always prints to the default printer.)

2. **Set the paper in the printer's driver**
   Printer → *Printing preferences*:
   - Paper size: the **3-inch / 80 mm roll** size
   - Paper cut: **cut at end of page / document** (wording varies by brand)

   The app sets the page to exactly 3 in × 4 in, so the driver cuts after every 4 in ticket.

3. **Create a launcher shortcut**
   Right-click the desktop → New → Shortcut, and paste this as the location
   (replace the URL with your GitHub Pages link):

   ```
   "C:\Program Files\Google\Chrome\Application\chrome.exe" --kiosk-printing --user-data-dir="C:\Users\Public\TokenPrinter" --app=https://YOUR-USER.github.io/YOUR-REPO/
   ```

   For Edge use `"C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` instead.

   - `--user-data-dir=...` starts a separate browser instance, so the flag is applied
     **even if normal Chrome is already open**. (Without it, `--kiosk-printing` is
     silently ignored whenever Chrome is already running.)
   - `--app=...` opens the page in its own clean window.

4. **Always open the app with that shortcut.** Click **Print Token** — the ticket goes
   straight to the printer.

If the page is opened any other way, Print Token shows the normal print dialog
(browsers do not allow a web page to skip it without the flag).

---

## Deploying to GitHub Pages (web UI)

1. Create a repo on github.com → *Add file → Upload files* → drop the three files → *Commit*.
2. *Settings → Pages* → Source: *Deploy from a branch* → `main` / `/ (root)` → *Save*.
3. After about a minute the URL appears on the same page.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Print dialog still appears | The page was not opened through the `--kiosk-printing` shortcut, or the flag was ignored. Use the shortcut from step 3 (it includes `--user-data-dir`). |
| Prints on the wrong printer / to PDF | The POS printer is not the Windows default printer (step 1). |
| Ticket is scaled down, cut off, or 2 tickets print | Set the driver's paper size to the 3-inch roll (step 2). The page itself is 3 in × 4 in. |
| No cut / cuts in the wrong place | Enable *cut at end of page* in the driver preferences. |
| Direct USB says "Access denied" | Expected on the standard Windows driver. The app switches to Browser print automatically. |
| Very long names | The name shrinks to fit, then wraps to two lines. |
