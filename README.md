# MX-5 Marketplace Feed / personal API

JSON endpoints of Mazda MX-5 Facebook Marketplace listings (UK-wide),
gathered and refreshed every 6 hours by Muse for Craig's MX-5 Marketplace
Watch app.

## Endpoints

Base: `https://raw.githubusercontent.com/Jeryn99/mx5-marketplace-feed/main/`

- `feed.json` — everything combined, deduped; each listing carries a
  `categories` array.
- `api/index.json` — endpoint directory with live counts.
- `api/vvt-cars.json` — 1.8 VVT cars that mention VVT (≤£900; £600 budget).
- `api/mk1-cars.json`, `api/mk2-cars.json`, `api/mk3-cars.json`,
  `api/mk4-cars.json` — whole cars by generation.
- `api/wheels.json`, `api/engines-gearboxes.json`,
  `api/suspension-brakes.json`, `api/exhausts.json`, `api/hardtops.json`,
  `api/body-panels.json`, `api/interior.json`, `api/lighting.json`,
  `api/breaking.json` — parts by type.
- `api/mk1-fog-lights.json`, `api/vvt-loom.json` — Craig's current hunts.
- `api/mx5-nearby.json` — MX-5 posts within ~50 miles of Bonnyrigg EH19.
- `api/my-listings.json` — Craig's own listings and their status.

All endpoints serve `Access-Control-Allow-Origin: *`. Listing fields:
`id`, `category`, `title`, `price_gbp`, `price_text`, `location`,
`distance`, `condition`, `year`, `mileage`, `transmission`, `listed_at`,
`first_seen_at`, `status`, `url`, `image_url`, `description`.

Note: `image_url` values are signed Facebook CDN links that expire; the
6-hour refresh replaces them. Apps should fall back to a placeholder if an
image fails to load.
