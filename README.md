# Omnigrow Growth Radar

Two separate prototype pages for Omnigrow.

| Folder | For | What it does |
|---|---|---|
| `radar/` | Internal use only | Customer Radar (scoring criteria used as search signals), Pipeline with scores and follow-ups, Weekly report, and a form to score a business |
| `customer-demo/` | Customer meetings | Shows how Omnigrow could work for a customer's own business, in five steps |

## How to run

Download the repository and open `radar/index.html` or `customer-demo/index.html` in a browser. There is nothing to install.

## Good to know

- Each page is one HTML file. Fonts load from Google Fonts.
- The sample businesses and buyers are invented. No live data sources are connected.
- Entries are saved only in the browser used. They are not stored in this repository or shared between devices.
- The score weights (Gap 40, Moment 35, Money 25) are a starting guess.
- If hosting these pages, host only `customer-demo/` for customers. The radar has no login.
