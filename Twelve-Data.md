# Twelve Data

StockTracker uses Twelve Data for quotes, symbol search, and historical prices. Mock mode is enabled by default
in the repository's `AppConfiguration.current` and requires no API key.

## Enable live data

1. Copy `Config/Secrets.example.xcconfig` to `Config/Secrets.xcconfig`.
2. Set your Twelve Data key in the local file:

   ```xcconfig
   TWELVE_DATA_API_KEY = your_api_key_here
   ```

3. Set `usesMockData` to `false` in `AppConfiguration.current` and rebuild.

`Config/Debug.xcconfig` and `Config/Release.xcconfig` include the secrets file when it exists.
The local file is ignored by Git. Keep the repository default in mock mode when committing local experiments.
A key from the app's former StockData provider is not compatible.

## Endpoints

| Endpoint | App use | Behavior |
| --- | --- | --- |
| `/quote` | Watchlist prices and detail statistics | Batched symbols; failed or partial batches preserve existing quotes |
| `/symbol_search` | Symbol and company-name search | US common stocks in USD, deduplicated by symbol |
| `/time_series` | Detail chart | Range-specific regular-session closing prices, sorted oldest first |

See the [Twelve Data API documentation](https://twelvedata.com/docs) for provider response schemas.

## History ranges

| Range | Interval | Requested bars | Visible window |
| --- | --- | --- | --- |
| 1D | `5min` | 78 | Latest exchange-local trading date |
| 1W | `30min` | 104 | Past seven calendar days through the latest bar |
| 1M | `1day` | 32 | Past calendar month through the latest bar |
| 1Y | `1week` | 54 | Past calendar year through the latest bar |

Requests set `timezone=Exchange`, `order=asc`, and `prepost=false`. The view model filters returned points by
exchange-local calendar dates relative to the latest available bar. This keeps the latest session visible on weekends
and holidays without requiring a market-calendar lookup. It is not designed for overnight trading sessions.

Intraday timestamps include a time; daily and weekly timestamps contain a date. Both are decoded in the exchange time zone,
including daylight saving time. Invalid prices, dates, duplicate timestamps, or mismatched metadata fail the request.

Changing ranges cancels the previous loading task. Successful results are cached by stock and range while the detail
view model exists. Each uncached live range makes another request. History is not included in quote polling.

## Mock responses

Quotes, search, and price history use deterministic synthetic JSON matching Twelve Data's response shapes.
Live and mock modes run through the same decoders. Missing mock data produces an error without making a network request.

The catalog contains AAPL, AMZN, GOOGL, META, MSFT, NVDA, and TSLA. Synthetic history ends on October 15, 2026;
the final weekly bar starts October 12. Each final price matches its mock quote. Generated dates skip weekends,
but do not simulate a historical holiday calendar. Mock data is intended for development and tests.

## Usage limits and availability

The previous project verification on **October 16, 2026** recorded Basic-plan limits of **8 API credits per minute**
and **800 per day**, with `/time_series` costing one credit per symbol. Treat this as a dated reference and check
[current pricing](https://twelvedata.com/pricing) before enabling live mode.

At those limits, seven watchlist quotes per refresh leave only one credit in that minute for search or history.
Continuous polling can exhaust the daily allowance. The app has search debounce and prevents overlapping quote refreshes,
but does not implement a provider-wide rate limiter.

The [historical prices guide](https://support.twelvedata.com/en/articles/5656039-how-to-get-historical-prices)
documents supported intervals and an `outputsize` maximum of 5,000. Instrument access and history availability depend
on account entitlements; the app does not assume unlimited history.

The previous verification also recorded Basic as internal non-display usage. Confirm the applicable display rights
with Twelve Data before distributing an app that uses live data.
