# NEC Voltage Drop & Wire Size Calculator

A zero-dependency, single-file static web utility for calculating electrical voltage drop, recommended AWG wire size, conductor power loss, and NEC 210.19 / 215.2 compliance for DC, Single-Phase AC, and Three-Phase AC circuits.

## Live URL
https://setaylabs.org/voltage-drop-wire-size-calculator/

## Standards & Methodology
- **Conductor Resistance:** NEC Chapter 9, Table 8 (uncoated copper & aluminum DC resistance at 75°C, ohms per 1,000 ft).
- **Ampacity:** NEC Table 310.16 (75°C column) with NEC 240.4(D) small-conductor overcurrent caps (14 AWG Cu = 15A, 12 AWG Cu = 20A, 10 AWG Cu = 30A).
- **Voltage Drop Limits:** NEC 210.19(A) Informational Note No. 4 / NEC 215.2(A)(4) (3% branch circuit, 5% combined feeder + branch).

## Architecture
- `index.html`: Single-file HTML/CSS/JS application with pure `window.calcEngine` domain logic, URL state persistence (`URLSearchParams`), inline SVG circuit diagram, and Schema.org JSON-LD.
- `ads.txt`, `robots.txt`, `sitemap.xml`: Static hosting & SEO configuration.
