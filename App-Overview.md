# App Overview

## Watchlist and search

The watchlist displays stock symbols, company names, prices, and daily percentage changes.
Search by symbol or company name to add or remove stocks. Search results are restricted to US common stocks
quoted in USD and deduplicated by symbol.

Sort by symbol, company name, or percentage change, in ascending or descending order.
Watchlist membership and sort preferences persist locally between launches. A fresh install starts with AAPL, MSFT, and TSLA.
Quotes refresh immediately when polling starts, then after a 60-second wait following each refresh attempt.
Failed refreshes preserve the previous quotes.

## Stock details

Open a stock to see its company name, symbol, price history, and trading statistics:

- Open and previous close
- Volume and average volume
- Today's high and low
- 52-week high and low

Prices use currency formatting; large volumes use compact notation such as 45M.

## Price chart

Choose **1D**, **1W**, **1M**, or **1Y** below the chart. The chart uses a smooth line, gradient fill,
and highlighted price point, with axis labels hidden. Drag to inspect a recorded price and its exchange-local date.
Release to return to the latest point. VoiceOver supports adjustable point selection.

For 1D, the percentage change compares the displayed price with the quote's previous close.
For longer ranges, it compares the displayed price with the first visible price. A dotted horizontal line marks
that baseline. The chart is green for a positive change and red otherwise; unavailable changes display a dash.

1D shows the latest available trading session. Longer ranges are calendar windows ending at the latest returned bar,
so weekends and market closures do not produce an empty chart simply because the market is closed.
Daily and weekly bars show dates without an intraday time.

## Current limits

- Mock mode has seven sample stocks and synthetic history. It does not represent current market prices.
- The integration is scoped to US common stocks in USD and regular trading sessions; overnight sessions are unsupported.
- History loads on demand. There is no automatic chart refresh or retry button.
- Successful history results are cached while the detail view model exists. Reopening the screen creates a fresh cache.
- Loading, empty-history, and failure states appear in the chart area.
- Live polling, searches, and uncached chart ranges share the account's API allowance. There is no provider-wide rate limiter.

See [Twelve Data](Twelve-Data) for intervals, mock behavior, and live-data requirements.
