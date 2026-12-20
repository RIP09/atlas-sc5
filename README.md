# AstroClimate Lens

A zero-login climate and space data explorer for school students, built for **ATLAS Hackathon 2026, track SC5 (Climate and Space Data Explorer)**.

Pick one of three real datasets, read the chart, and switch between a Grade 6-8 and a Grade 9-12 explanation of the same line.

## What it does

- **Three preloaded public datasets**, no API keys, no account:
  - Global land-ocean temperature anomaly (NASA GISTEMP v4), 1880-2025
  - Atmospheric CO2 at Mauna Loa (NOAA Global Monitoring Laboratory), 1959-2025
  - Solar activity: yearly mean sunspot number (WDC-SILSO, Royal Observatory of Belgium), 1700-2025
- **Interactive SVG charts** with labelled axes, yearly and decade-average views, hover and keyboard readouts of exact values.
- **Reading-level toggle**: the same chart, explained in two registers. Numbers are computed from the same array that draws the line, so the words and the chart always agree.
- **Three clickable starter questions** per dataset, answered with figures computed from the selected data.
- **Takeaways and a three-question check** with instant feedback.
- **Data note** naming every source file, the units, the limits, and how the explanations are generated.

## Sources

| Dataset | Publisher | File |
| --- | --- | --- |
| Global temperature anomaly | NASA Goddard Institute for Space Studies (GISTEMP v4) | https://data.giss.nasa.gov/gistemp/tabledata_v4/GLB.Ts+dSST.csv |
| Atmospheric CO2 | NOAA Global Monitoring Laboratory (Mauna Loa) | https://gml.noaa.gov/webdata/ccgg/trends/co2/co2_annmean_mlo.csv |
| Sunspot number | WDC-SILSO, Royal Observatory of Belgium | https://www.sidc.be/SILSO/DATA/SN_y_tot_V2.0.csv |

All three files were retrieved on 20 December 2026 and are embedded in `index.html`, so the app works offline and cannot drift from its sources.

## How the explanations are generated

No AI service is called at runtime. Each dataset has two hand-written explanations, one per reading level, written against the real data. Where a sentence needs a figure, the app computes it from the embedded series at load time. The three starter-question answers work the same way. AI tools were used during development to write the code, the explanation templates and the copy; the runtime is plain JavaScript.

## Tech

One HTML file. No frameworks, no build step, no trackers, no cookies, no network calls. Charts are hand-drawn SVG. Open `index.html` in any browser, on a phone or a laptop.

## Team

Deepanshu Murmu.
