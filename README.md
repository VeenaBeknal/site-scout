# Site Scout: Retail Trade-Area Assessment Tool

Site Scout scores any US location from 0 to 100 for retail potential, using the same kinds of signals that retail site-selection teams use. Enter an address or click the map. The tool pulls Census demographics for the surrounding area, maps nearby chain stores and restaurants, and shows how each signal contributed to the score.

It is a single HTML file with no backend. Everything runs in the browser and is hosted on GitHub Pages.

## Data sources

All sources are free. Only the Census API uses a key, and that key is free.

| Source | Used for |
|---|---|
| US Census ACS 5-year API | Income, education, age, household mix, homeownership, home values. Uses the 2020–2024 release and checks for a newer one at load. |
| FCC Area API | Converts 15 sample points (out to 2.5 miles) into Census tract IDs |
| Census TIGERweb | Tract boundaries for the map, and land area for density |
| OpenStreetMap (Overpass API) | Locations of 117 chains across grocery, fast food, casual dining, big box, off-price, pharmacy, convenience, fitness, and auto parts, plus all other food and retail spots within 2 miles |
| OpenStreetMap (Nominatim) | Address search, with the Census geocoder as a backup |

## How to use it

1. Type an address or place and click **Assess**, or click anywhere on the map.
2. Choose a **scoring profile**. Each one weights the same signals differently:
   - **General retail vitality**: balanced weights
   - **Premium grocer**: education and income weigh most (how Whole Foods and Trader Joe's screen locations)
   - **Family QSR**: family households, road access and nearby chains (how Chick-fil-A screens)
   - **Coffee/café**: density, education and access (how Starbucks screens)
   - **Value retail**: income and education are reversed, so lower scores higher (how Dollar General screens)
3. Read the score and the **Why this score** table. Each row shows the raw value, its national percentile, its weight in the profile, and the points it added. Switching profiles re-scores instantly without new data calls.
4. The map shows 1, 3 and 5 mile rings, tract boundaries (dashed), chain locations colored by tier (green = premium, blue = mid-market, orange = value), and gray dots for other food and retail within 2 miles.

## Scoring model

`score = sum of (signal percentile × profile weight)`. If a signal can't be loaded, its weight is spread across the others.

| Signal | How it's computed |
|---|---|
| Household income | Average of tract median incomes, weighted by households, compared with national tract benchmarks |
| Bachelor's degree or higher | Share of adults 25+ across the sampled tracts |
| Population density | Total population ÷ total land area of the sampled tracts |
| Family households | Family households ÷ all households |
| Homeownership | Owner-occupied ÷ occupied housing units |
| Nearby chains (co-tenancy) | Distinct chains within 5 miles. Premium-tier chains count 4× a mid-market chain, on the idea that choosy site selectors have already vetted the area |
| Road access | Largest road type within about 0.4 miles (highway = 100, local streets only = 30). Stands in for traffic counts |
| Retail vitality | Count of other food and retail locations within 2 miles |

The percentile benchmarks in `BENCH` are approximate national distributions for 2020–2024. **Recalibrate benchmarks** replaces them with exact values computed from every US tract (about 84,000) via the Census API. It takes a minute or so, saves the result in your browser, and prints a `BENCH` block to the console that you can paste into the file. Density benchmarks stay approximate because the ACS API doesn't include land area.

## Engineering notes

- **No backend.** Every data source was chosen because it allows direct browser requests (it sends CORS headers), so the page works on static hosting.
- **Fallbacks for every service.** Leaflet loads from unpkg, then jsDelivr, then cdnjs. Geocoding falls back from Nominatim to the Census geocoder. Tract lookup falls back from the FCC API to the Census geocoder. Overpass has a second mirror. If the Census data API is blocked on a network, requests retry and then go through a public CORS proxy, since the data is public.
- **Clear failures.** Errors name the service that failed, and a built-in connectivity check tests all nine hosts so a blocked network can be diagnosed in seconds.
- **Light on shared servers.** Tract lookups run at most five at a time.

## Known limitations

- **Sampling error.** Tract-level ACS estimates are noisy in small tracts. Treat differences of a few points as noise.
- **OpenStreetMap coverage.** National chains are well covered but not perfectly. A missing pin means missing map data, not a confirmed gap.
- **Road type is not traffic.** Real traffic counts come from state DOTs and aren't included yet.
- **Rings, not drive times.** Drive-time areas would need a routing service such as OpenRouteService.
- **Shared free servers.** Overpass and Nominatim are community-run. Heavy traffic can cause brief errors; retrying usually works.
- **Very dense areas.** The store query is capped at 2,500 results. In places like Manhattan, some chains may be dropped.
- **Public API key.** The Census key is visible in the page source. That's unavoidable without a backend and acceptable for a free, rate-limited key.
- **US only.**

## Code map

Everything is in `index.html`:

- `ANCHORS`: the chain catalog, one line per chain with a strict matching pattern (`rx`), a looser search pattern for Overpass (`q`) and a tier. Add a chain by adding a line.
- `BENCH`: percentile benchmarks
- `PROFILES`: weights per profile (each sums to 1; `inv` lists signals to reverse)
- `sampleTracts → fetchACS → fetchTractGeo → fetchPOIs → fetchRoads`: data pipeline
- `aggregate()` / `scoreArea()`: combine tract data, then score
- `drawMap()` / `render()`: map layers and results panel

Built for research and learning, not investment decisions. The signals are based on published site-selection practices of US retailers including Costco, Chick-fil-A, Whole Foods, Aldi and Dollar General.
