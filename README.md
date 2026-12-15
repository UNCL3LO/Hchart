# HIS Programme Dashboard (Chart.js demo)

A single-page health programme dashboard built with plain JavaScript and Chart.js. It shows how programme indicators can be explored by programme, county and facility, the kind of drill-down view used with DHIS2 data.

**Data is synthetic.** Values are generated in the browser from a fixed seed. No real patient or facility data is included.

## Features

- Programme filter (HIV, RMNCAH, NCDs), each with its own indicator
- Monthly trend line chart (Jan to Nov 2026)
- County comparison bar chart with **click-to-drill-down** into facilities
- Summary cards: latest month, change versus the previous month, year-to-date total, top performer
- Responsive layout, light and dark mode, keyboard-focusable controls

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

To host it free, enable **GitHub Pages** (Settings > Pages > deploy from the `main` branch).

## Connecting to real DHIS2 data

Data loading lives in one function, `load()`, in `index.html`. To use a DHIS2 instance, replace it with a call to the analytics API and map the response to rows of `{programme, county, facility, month, value}`:

```
GET /api/analytics?dimension=dx:<indicatorUid>&dimension=pe:LAST_12_MONTHS&dimension=ou:<orgUnitUid>;LEVEL-3
```

Handle authentication and CORS on the server side, and never commit credentials.

## Tech

- JavaScript (ES6), HTML, CSS
- [Chart.js](https://www.chartjs.org/) 4.4.1 via CDN

## Possible next steps

- Fetch from the DHIS2 analytics API
- Add a reporting-period selector
- Export the filtered view to CSV
