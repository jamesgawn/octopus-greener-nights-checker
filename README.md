# Octopus Energy Greener Nights Checker

A Vue.js web application that displays greener nights forecast information from the Octopus Energy GraphQL API.

## Features

- 🌙 View greener nights forecast data
- � Real-time greenness scores and indices
- 🎨 Clean, responsive design with Tailwind CSS
- 🔋 Color-coded greenness levels
- ⚡ Auto-loads data on page load

## Usage

Simply open `index.html` in a web browser. The app will automatically fetch and display the greener nights forecast.

## How It Works

The app queries the Octopus Energy GraphQL API at:
```
https://api.backend.octopus.energy/v1/graphql/
```

It uses the `greenerNightsForecast` query to retrieve:
- Date of the forecast period
- Whether it's a greener night
- Greenness score (0-100)
- Greenness index rating

## Running Locally

No build process required! Just open the file:

```bash
open index.html
```

Or serve it with a simple HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`

## Technology Stack

- **Vue 3** - JavaScript framework (via CDN)
- **Tailwind CSS** - Utility-first CSS framework (via CDN)
- **GraphQL** - API query language
- No build tools or dependencies required!

## Color Coding

- **Green**: High greenness score (≥75)
- **Orange**: Medium greenness score (≥50)
- **Red**: Low greenness score (<50)
