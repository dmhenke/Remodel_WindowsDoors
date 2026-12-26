# Remodel bid comparison

Static page with five tabs:

- **Windows & doors**: window and door bids compared opening by opening (required size and operation, each bidder's drawing, price, match status, U-factor).
- **Ducted heat pump** (`#ducted`): ducted requirements and bids.
- **Dual fuel vs HP only** (`#dualfuel`): 20-yr Monte Carlo comparison of a 3 t heat pump with a gas furnace vs with an electric heat kit. Content lives in `dualfuel.html` (also viewable on its own) and is loaded into the tab.
- **3D model** (`#model`): interactive, to-scale model of the Skyline remodel from the 11.06.2026 permit set. Orbit it, walk through it room by room, or take the guided tour. One self-contained file, `model3d.html` (also viewable on its own), loaded into the tab. Eight still renderings of the same model are in `photos/`. The Colors panel changes the front door, garage door, kitchen backsplash and bathroom tile. Furniture, colors, planting, the raised ceiling in bedroom 104 and the lower-level bar and refrigerator are design ideas, not part of the permit set; not for construction.
- **HVAC / heat pumps, ductless (superseded)** (`#hvac`): heat pump bids checked requirement by requirement against the Skyline ductless spec (cassettes and floor units only). Shows each bidder's own spec sheet or quote, quoted price, and a meets / caveat / fails / not-documented status per requirement.

## Publish with GitHub Pages
1. Copy `index.html`, `dualfuel.html`, `model3d.html`, `photos/`, `img/` and `.nojekyll` to the repository root and push to `main`.
2. In the repository: Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
3. The site appears at https://dmhenke.github.io/Remodel_WindowsDoors/ (HVAC tab: `.../#hvac`) within a minute or two.

All data is embedded in `index.html`; there is no build step. Window/door data is regenerated from `Window_Door_Bid_Comparison.xlsx`; HVAC data (the `hvacdata` JSON block) follows `hvac_work/bids_and_specs/HVAC_Bid_Evaluation.md`. HVAC images live in `img/hvac/`; customer details are cropped out of local contractor quotes because this repository is public.
