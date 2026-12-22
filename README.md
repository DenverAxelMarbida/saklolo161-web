# Saklolo 161: Dispatcher Dashboard

The control room web app for **Saklolo 161**, an emergency reporting and dispatch system for Marikina City. Dispatchers triage incoming reports, assign stations and units, follow incidents on a live map and review evidence.

**Live:** https://saklolo161-web.vercel.app (staff sign-in required)

![Dispatcher map with live alerts](docs/screenshots/dashboard.png)

## The system

| Repository | Role |
|---|---|
| [saklolo161-backend](https://github.com/DenverAxelMarbida/saklolo161-backend) | REST API, authentication, SMS and external data |
| **saklolo161-web** (this one) | Dispatcher dashboard |
| [saklolo161-mobile](https://github.com/DenverAxelMarbida/saklolo161-mobile) | Citizen reporting app |

## Features

- Active queue with category filters and new-incident notifications
- Triage, dispatch and live tracking with routes and arrival estimates
- Evidence gallery and resolved-incident log
- Weather and river level cards
- Admin-only management of staff accounts, stations and units

## Tech stack

React 19, Vite, Tailwind CSS v4, Mapbox GL, Firebase Authentication, Axios, Vitest with React Testing Library, oxlint.

## Run locally

```bash
npm ci
npm run dev
```

Create a `.env` file from `.env.example`:

| Variable | Purpose |
|---|---|
| `VITE_API_BASE_URL` | Backend URL, for example `http://localhost:5000` |
| `VITE_MAPBOX_TOKEN` | Mapbox public token |
| `VITE_FIREBASE_API_KEY`, `VITE_FIREBASE_AUTH_DOMAIN`, `VITE_FIREBASE_PROJECT_ID`, `VITE_FIREBASE_APP_ID` | Firebase client settings for staff sign-in |

## Checks

```bash
npm run lint
npm test       # 482 tests in 26 files
npm run build
```

## Project structure

```text
src/components   screens and UI
src/hooks        polling, map and weather data
src/lib          API client, auth, configuration, formatting
test             component and unit tests
```

## Team and my role

I was Lead Full-Stack Developer and Project Manager. Contributors: [@DenverAxelMarbida](https://github.com/DenverAxelMarbida), [@Dokja51-49](https://github.com/Dokja51-49), [@XTiaaaaan](https://github.com/XTiaaaaan).
