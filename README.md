# evcsPLUS charger locator

Driver-facing EV charger locator for evcsPLUS, published with GitHub Pages at **https://go.evcsplus.com** (until the domain is connected: https://nherron2323.github.io/evcsplus-charge/).

- **Short charger links:** `go.evcsplus.com/evc001` opens charger EVC001 directly. Any number works automatically; GitHub Pages serves `404.html` (a copy of `index.html`) for these paths and the page reads the charger number from the address. No website pages need to be made per charger.
- **Locations:** edit `locations.json`. Each site has a name, address, `lat`/`lon` (right-click the spot in Google Maps to copy them), price, hours and chargers. Each charger has a short number (`code`, EVC001, EVC002…, in order, never reused) and, once installed, its Bobacharge serial number (`sn`). Chargers are 11.5 kW unless a charger says otherwise. `status: "coming-soon"` lists a site under Coming soon; `hidden: true` keeps it off the list while its links still work.
- **Labels:** `qr.html` prints QR labels (short link by default) with the typed link underneath.
- **Tracking:** QR scans, Coming soon sign-ups and location suggestions go to the "evcsPLUS QR Scans" Google Sheet through the Apps Script web app in `CONFIG.trackUrl` (`scan-tracker-script.gs` is a copy of that script).
- **Editing:** `index.html` and `404.html` must stay identical. After changing `index.html`, copy it over `404.html`.
