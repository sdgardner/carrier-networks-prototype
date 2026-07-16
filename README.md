# Carrier Networks Prototype

A uShip carrier operations console prototype, built on the **Skid (uShip) design system**.

## Views
- **Lanes / Map / Lane detail** — lane health, bench coverage, network map
- **Customers / Carriers / Reports**
- **Assign Loads** — drag-to-assign flow with uShip-score-ranked carriers
- **Persona switcher** — Carrier · Managed service · Shipper hubs
- **Shipper hub** — shipment KPIs, tasks, and a Top Carriers governance table (approve / hold / block, auto-book)

## Run locally
The prototype loads `support.js` and the Skid `_ds/` bundle via relative paths, so serve it over HTTP rather than opening the file directly:

```bash
npx http-server "." -p 8770 -c-1
```

Then open <http://localhost:8770/Carrier%20Networks%20Prototype.html>.

## Structure
```
Carrier Networks Prototype.html   the prototype (markup + inline JS)
support.js                        runtime
_ds/skid-uship-design-system-…/   Skid design system bundle
  ├─ tokens.css · colors_and_type.css · components.css · styles.css
  ├─ _ds_bundle.js
  └─ fonts/                       Lato (10 weights)
```

<!-- pages redeploy trigger -->
