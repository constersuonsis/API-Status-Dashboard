# API Status Dashboard

Single Page Application built with Vue 3 + Vite + Tailwind CSS.

## Features

- Service health overview (`healthy`, `degraded`, `outage`).
- Live mock refresh every 10 seconds.
- KPI cards for total services, healthy count, average latency, average uptime.
- Search and status filters.
- Responsive layout for desktop and mobile.

## Tech Stack

- Vue 3
- Vite
- Tailwind CSS

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run preview
```

## Project Structure

- `src/App.vue` - dashboard shell and state logic.
- `src/components/ServiceCard.vue` - reusable service card component.
- `src/main.js` - app entry.
- `src/style.css` - Tailwind imports and global styles.
- `vite.config.js` - Vite config with Vue plugin.
