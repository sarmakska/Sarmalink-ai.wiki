# Live Tools

`lib/tools/live.ts` exposes three async functions that read from free, no-key public APIs. Use them as the implementation for any tool-calling path that needs current data.

## getWeather(location)

Source: Open-Meteo (`open-meteo.com`). Free, no key.
Rate limit: a soft cap of about 10 000 requests/day.

```ts
import { getWeather } from '@/lib/tools/live'

const w = await getWeather('London')
// { location, latitude, longitude, temperatureC, windKph, weatherCode, timeIso }
```

The function does a geocoding lookup first, then a current-conditions request.

## getExchangeRates(base, targets?)

Source: Frankfurter (ECB rates, `frankfurter.app`). Free, no key.
Rate limit: fair use, no documented hard cap.

```ts
const fx = await getExchangeRates('GBP', ['EUR', 'USD'])
// { base: 'GBP', date: '2026-06-01', rates: { EUR: 1.18, USD: 1.27 } }
```

`targets` is optional. Omit it to receive every quoted currency.

## getNews(query?)

Source: Hacker News via Algolia (`hn.algolia.com`). Free, no key.
Rate limit: no documented hard cap.

```ts
const n = await getNews('rust')
// { items: [{ title, url, points, author, createdAt }] }
```

Omit `query` to read the front page.

## Wiring into chat

When the auto-router or smart classifier returns `live`, your chat path can dispatch to one of these tools and append the structured result to the system prompt before the model runs. None of them require an API key, so they cost zero per call.
