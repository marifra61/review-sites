# KILN

A craft tool for generating landing pages and small websites for local businesses, with Google reviews as the centerpiece — not a buried testimonial row.

Built for an operator: look up the place, answer a short interview, drop design refs, fire a site.

## Run

```bash
npm install
npm run dev
```

Open http://localhost:3000

`bun install` then `bun run dev` works the same.

Production:

```bash
npm run build
npm start
```

## Environment

Copy `.env.example` to `.env.local` if you want live Google lookups.

| Variable | Required | Purpose |
| --- | --- | --- |
| `GOOGLE_PLACES_API_KEY` | No | Places API (New) server-side lookup |

When the key is missing, or a request fails, the builder continues in **demo / manual mode**. The flow never blocks on Google.

### Places API (New) used

1. **Text Search** — POST https://places.googleapis.com/v1/places:searchText
   Headers: X-Goog-Api-Key, X-Goog-FieldMask
   Body: `{ "textQuery": "...", "pageSize": 6 }`
   Fields: places.id, displayName, formattedAddress, rating, userRatingCount, types, photos

2. **Place Details** — GET https://places.googleapis.com/v1/places/{placeId}
   Fields: reviews (author, rating, text, relative time, profile photo), regularOpeningHours, nationalPhoneNumber, googleMapsUri, websiteUri, photos, location

3. **Place Photos** — GET https://places.googleapis.com/v1/{photo.name}/media
   Proxied at `/api/places/photo` so the key never reaches the browser.

Enable **Places API (New)** on the Google Cloud project that owns the key.

## Demo mode

On first load the bench already has **Pietra Forno** — a fictional-but-plausible Brooklyn wood-fired pizzeria (4.8 stars, 214 reviews, six real-feeling quotes). Open it and you land in preview, not an empty studio.

Skip lookup, skip questions, skip refs: generation still produces a full site from category defaults. Answers you do give change headline, CTA, services, tone, page count, color, and which layout family is used.

## Persistence

Projects are JSON files under `data/projects/` (git-friendly). Uploads land in `public/uploads/{projectId}/`. No database.

On Vercel the seeded Pietra Forno ships with the repo. New projects write to the serverless filesystem, which is ephemeral — fine for a demo, not a multi-user store.

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel: Add New → Project → Import the GitHub repo.
3. No extra config. Optional: set GOOGLE_PLACES_API_KEY in project Environment Variables.
4. Deploy.

## Layout families

Generation is deterministic templates, not an LLM.

- **Editorial** — restaurant / hospitality. Fraunces + Literata. Giant rating, menu rhythm, pull-quotes.
- **Quiet luxury** — law, medical, advisory. Cormorant Garamond + Public Sans. Paper, large type, letters.
- **Trade** — gym, auto, contractor. Oswald + Archivo. Heavy type, stamp rating, proof wall.
- **Beauty** — salon / spa. Italiana + Jost. Oversized review as hero, lookbook services.

Design ref screenshots are sampled for dominant colors (PNG/JPEG via pngjs / jpeg-js). WebP uploads are stored; color sampling skips undecodable formats.

## Routes

- `/` — studio home, project list, new project
- `/projects/[id]` — lookup → interview → refs → preview
- `/p/[id]` — public generated site (`/about`, `/contact` when multi-page)
- `/api/places/search`, `/api/places/details`, `/api/places/photo`
- `/api/projects`, `/api/projects/[id]`
- `/api/upload`, `/api/generate`, `/api/export/[id]`
