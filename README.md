# evcsPLUS charger locator

Driver-facing EV charger locator for evcsPLUS, published with GitHub Pages at **https://go.evcsplus.com** (until the domain is connected: https://nherron2323.github.io/evcsplus-charge/).

- **Short charger links:** `go.evcsplus.com/evc001` opens charger EVC001 directly. Any number works automatically; GitHub Pages serves `404.html` for these paths and the page reads the charger number from the address. No website pages need to be made per charger.
- **Locations:** edit `_data/locations.json`. GitHub Pages (Jekyll) writes the list straight into the page when it publishes, so drivers' phones don't download it separately. Each site has a name, address, `lat`/`lon` (right-click the spot in Google Maps to copy them), price, hours and chargers. Each charger has a short number (`code`, EVC001, EVC002…, in order, never reused) and, once installed, its Bobacharge serial number (`sn`). Chargers are 11.5 kW unless a charger says otherwise. `status: "coming-soon"` lists a site under Coming soon; `hidden: true` keeps it off the list while its links still work.
- **Pre-printed stickers:** `qr.html` → Print → Number range prints any range (e.g. EVC001–EVC050) before the chargers exist. A number not in the list yet shows "This charger isn't active yet". To activate one, add a charger with that `code` and its Bobacharge `sn` to a site in `_data/locations.json`; the printed sticker starts working as soon as GitHub publishes (about a minute).
- **Labels:** `qr.html` prints QR labels (short link by default) with the typed link underneath.
- **Tracking:** QR scans, Coming soon sign-ups and location suggestions go to the "evcsPLUS QR Scans" Google Sheet through the Apps Script web app in `CONFIG.trackUrl` (`scan-tracker-script.gs` is a copy of that script).
- **Editing the page:** the locator lives in `_includes/locator.html`; `index.html` and `404.html` both just include it.
