# BMW ChargeCalc

Mobile-first installable PWA for estimating BMW i4 M50 public charging costs and time.

## Publish with GitHub Pages
The repository must be public on GitHub Free for free Pages hosting.
1. Open **Settings → Pages**.
2. Select **GitHub Actions** as the Build and deployment source (or let the included workflow enable it).
3. The workflow deploys the root of the repository on every push to `main`.
4. Open the Pages URL in iPhone Safari → Share → Add to Home Screen.

## Calculation notes
- Editable usable-battery default: 81.3 kWh.
- Public DC charging power is capped at 205 kW for the vehicle.
- The state-of-charge curve is a published reference curve, normalised against indicative 10–80% charging benchmarks: 50 kW = 72 min, 150 kW = 34 min, 350 kW = 28 min.
- It is an estimate, not BMW telemetry. Temperature, preconditioning, battery condition, charger sharing and station limits affect actual sessions.
- Cost uses grid energy adjusted by the selected efficiency and the tariff in p/kWh, plus any session fee.
- Recent sessions are stored locally in the browser; no session data is sent to a server.
\n\n## v1.3 – Octopus Intelligent Go comparison\n- Adds a public-versus-home charging comparison using a configurable 7p/kWh off-peak rate and six discounted hours per day.\n- Standard-rate price, home charger power and home charging efficiency are editable.\n- Models one six-hour discounted allocation per session; any remaining grid energy is priced at the standard rate.\n