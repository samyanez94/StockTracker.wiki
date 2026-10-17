# Architecture

## Request flow

SwiftUI views call observable view models, which depend on `StockServicing`:

```swift
func fetchQuotes(symbols: [String]) async throws -> [Quote]
func searchStocks(query: String) async throws -> [Stock]
func fetchTimeSeries(symbol: String, range: StockChartRange) async throws -> [StockPricePoint]
```

`StockService` constructs the provider-specific requests internally. Its private generic `fetch` helper either
loads mock JSON or fetches an HTTP response with `URLSession`. Both paths use the same request decoder.
Mock mode never falls back to networking. An empty quote request returns immediately.

`StockRequest` describes URL construction, decoding, and mock data. The Twelve Data request and response types
translate provider payloads into app models without exposing those payloads to views or test doubles.

## App state

`AppFactory` reads `AppConfiguration.current`, creates the service and persistence store, and restores the watchlist.
`WatchListViewModel` owns stocks, quotes, search results, and sorting state.

`StockSearchController` debounces searches by 300 milliseconds by default and cancels superseded work.
The view model checks the current query before applying results. Clearing search cancels pending work.

`QuoteRefreshController` prevents overlapping nonempty refreshes. Polling refreshes immediately and waits 60 seconds
after each attempt, stopping when its calling task is cancelled. Failed or partial quote batches leave existing quotes intact.

## Detail state and chart presentation

`StockDetailViewModel` exposes loading, loaded, and failed states. `StockDetailView` starts a task keyed by symbol and
selected range. Changing the range clears selection and cancels the prior task. Request identities prevent late responses
from overwriting newer results, even when the underlying service does not cooperate with cancellation.

Successful results, including empty arrays, are cached by symbol and range for the view model's lifetime.
Failures are not cached. `StockChartRange` defines request intervals, sample counts, labels, and exchange-local calendar filtering.

`StockPriceChart` renders the series and handles selection. `StockPriceChartData` derives the selected point,
chart scale, formatted date, and accessibility description. `StockPriceChartHeader` displays price and percentage change;
`StockStatsView` presents quote statistics.

The change formula is `(displayed price - baseline) / baseline * 100`. The baseline is the previous close for 1D
and the first visible price for other ranges. Missing or invalid baselines produce an unavailable change.
The baseline is included in the chart's vertical scale.

## Persistence

`WatchlistStore` implements `WatchlistStoring` using `UserDefaults`. It stores the watchlist as encoded JSON and
sort preferences as raw values. Quotes and history are not persisted. A missing saved watchlist uses the app's initial stocks;
a saved empty watchlist remains empty.

## Code and tests

- `StockTracker/Models` — stocks, quotes, chart points, ranges, and presentation data
- `StockTracker/Views` — watchlist, search rows, detail, statistics, and chart components
- `StockTracker/ViewModels` — observable watchlist and detail state
- `StockTracker/Services` — service interface, controllers, persistence, and Twelve Data requests
- `StockTracker/Utils` — formatting, sorting, and point selection
- `StockTrackerTests` — Swift Testing suites and service test doubles

Tests cover decoding, mock responses, search and refresh behavior, persistence, sorting, range filtering,
chart selection and calculations, caching, cancellation, and stale responses. See [Development](Development) for running them.
