# MWITONGO E&E — Company landing page

A Vite-built marketing site for MWITONGO E&E Co. Ltd. in Dar es Salaam. The current landing page presents service areas, company information, an FAQ and an interactive contact map.

## Run locally

Use Node.js and npm. Install the versions pinned by the lockfile:

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. To check or preview a production build:

```sh
npm run lint
npm run typecheck
npm run build
npm run preview
```

The build writes `dist/`. No backend credentials are required for the landing page. The map uses Leaflet from a CDN and OpenStreetMap tiles, so it needs internet access. Before publishing, review the displayed contact details, company claims and map pin; the newsletter interaction is not connected to a mailing service in this checkout.

## Where to make changes

| Path | Contents |
| --- | --- |
| `index.html` | Main landing page, section copy, and browser/social metadata |
| `public/landing.css` | Page styling and responsive layout |
| `public/landing.js` | Site interactions, FAQ and map |
| `public/favicon.svg` | Local MWITONGO initials mark |
| `src/` | Retained React/TypeScript scaffold; the landing page is served from `index.html` |
