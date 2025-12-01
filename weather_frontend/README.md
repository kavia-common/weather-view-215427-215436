# Ocean Weather (Svelte)

A simple, modern weather app. Search for a city and view current weather.
- Ocean Professional theme (blue with amber accents)
- Debounced search with Enter submit
- Loading and error states
- Configurable API base via `VITE_API_BASE`; falls back to Open‑Meteo (no API key)

## Run locally
```bash
npm install
npm run dev
```
App runs on http://localhost:3000

## Environment variables
- VITE_API_BASE: Optional base URL to a custom weather API. If set, the app calls `${VITE_API_BASE}/weather?city=<CITY>`.
  The response is adapted into the UI. If the endpoint fails or is unset, the app falls back to Open‑Meteo.
- Other variables are not required for this app.

Tip: To test fallback, leave `VITE_API_BASE` unset.

## Custom API response shape
Expected fields (others ignored):
```json
{
  "city": "London",
  "country": "GB",
  "temperatureC": 18.4,
  "condition": "Cloudy",
  "humidity": 72,
  "windKph": 19,
  "icon": "☁️"
}
```

## Styling
Colors and layout are defined in `src/app.css`. Components use a card layout with rounded corners, subtle shadows and gradient accents.
