# 🌱 EcoTrip: CO₂ emissions calculator

[![Deploy to GitHub Pages](https://github.com/nicollasfrazao/eco-trip/actions/workflows/deploy.yml/badge.svg)](https://github.com/nicollasfrazao/eco-trip/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An interactive calculator of the CO₂ emitted by a trip, made to help people choose more sustainable ways to travel. Pick two cities, compare transport modes and see the environmental impact of each one.

**Live demo:** https://nicollasfrazao.github.io/eco-trip/

![EcoTrip: São Paulo to Rio de Janeiro by bus](docs/screenshot.png)

> The interface is in Portuguese (Brazil).

## Features

- **Automatic distance**: pick the origin and destination among 40+ Brazilian cities and the distance is filled in
- **Transport comparison**: bicycle, car, bus and truck side by side
- **Savings**: how much CO₂ you save compared to going by car
- **Carbon credits**: how many credits would offset the trip, and their estimated price
- **Manual distance**: for routes that are not in the dataset
- **Responsive**: desktop, tablet and mobile

## Emission factors

Average CO₂ emission per kilometre:

| Transport | kg CO₂/km |
|-----------|-----------|
| 🚲 Bicycle | 0.000 |
| 🚌 Bus | 0.089 |
| 🚗 Car | 0.120 |
| 🚚 Truck | 0.960 |

## Tech stack

- HTML5, CSS3 (custom properties, BEM) and plain JavaScript, with no build step and no dependencies
- GitHub Actions deploying to GitHub Pages

The code is split by responsibility:

| File | Role |
|------|------|
| `js/routes-data.js` | Route dataset (Brazilian cities and distances) |
| `js/config.js` | Emission factors and global settings |
| `js/calculator.js` | Emission, comparison and carbon-credit calculations |
| `js/ui.js` | Rendering and DOM updates |
| `js/app.js` | Startup and event wiring |

## Running locally

```bash
git clone https://github.com/nicollasfrazao/eco-trip.git
cd eco-trip
```

Then open `index.html` in a browser. There is nothing to install or build.

## Deployment

Every push to `master` deploys to GitHub Pages through `.github/workflows/deploy.yml`. It can also be triggered by hand from **Actions → Deploy to GitHub Pages → Run workflow**.

## Ideas for next steps

- More routes, including international ones
- Other transport modes (plane, train)
- Up-to-date emission factors
- Interactive charts, dark mode and an English interface

## About

Built by Nícollas Frazão for the [DIO](https://dio.me) GitHub Copilot course, with GitHub Copilot as a pair programmer.

Licensed under the [MIT License](LICENSE).
