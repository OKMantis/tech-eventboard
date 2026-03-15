# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start Vite dev server with HMR
npm run build     # TypeScript compile + Vite production build
npm run lint      # Run ESLint
npm run preview   # Preview production build locally
```

There are no tests configured in this project.

## Architecture

**Stack:** React 18 + TypeScript, Vite, React Bootstrap, React Router DOM v7, FontAwesome

**Deployment:** GitHub Pages at base path `/tech-eventboard/`. Auto-deploys on push to `main` via `.github/workflows/main.yml`. The `vite.config.ts` sets `base: '/tech-eventboard/'` and `public/404.html` handles SPA routing redirects.

**Backend:** All data comes from an external API at `https://tokyo-events.herokuapp.com`. The API URL is hardcoded — no environment variables are used. Two endpoints:
- `GET /api/events?city={city}` — list of tech events
- `GET /api/groups?city={city}` — list of event groups (Meetup, Eventbrite, Doorkeeper, Luma)

**Data flow:** `EventsIndex.tsx` is the main container — it reads the `city` query param from the URL (defaults to `tokyo`), fetches events and groups, filters to future events only, and renders both a list view and calendar view. Each `EventItem` independently fetches groups to resolve the event's platform icon, which results in redundant API calls.

**Types:** Defined in `src/types.tsx`. Core types are `EventType` and `GroupType`.

**Utilities:** `src/utils.tsx` contains shared helper functions.

**Routing:** Single route with `?city=` query param to switch cities (e.g. `?city=nyc`). React Router is used for navigation.
