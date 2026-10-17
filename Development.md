# Development

## Run the app

The project targets iOS 26.4 or later and uses Swift 5 language mode. Use a compatible Xcode installation and simulator runtime.

1. Open `StockTracker.xcodeproj`.
2. Select the `StockTracker` scheme and an iPhone Simulator.
3. Keep `AppConfiguration.current.usesMockData` set to `true`.
4. Build and run. Mock mode requires no API key or backend setup.

For a physical device, configure signing with your development team.
See [Twelve Data](Twelve-Data) for optional live-mode setup. Keep real API keys out of source control.

## Tests and previews

Run the `StockTrackerTests` target with **Product > Test** in Xcode. Tests use Swift Testing with local mock data
and service doubles; they do not require a live API key.

For command-line testing, list available destinations:

```sh
xcodebuild -showdestinations -project StockTracker.xcodeproj -scheme StockTracker
```

Then substitute an available simulator ID:

```sh
xcodebuild test \
  -project StockTracker.xcodeproj \
  -scheme StockTracker \
  -destination 'platform=iOS Simulator,id=SIMULATOR_ID' \
  CODE_SIGNING_ALLOWED=NO
```

Use the SwiftUI previews alongside the views for focused layout work. Use the simulator to verify navigation,
chart dragging, and state transitions.

## Formatting

The project uses SwiftFormat. When it is installed, format the Swift files you changed using the project's language mode:

```sh
swiftformat path/to/ChangedFile.swift --swift-version 5.0 --cache ignore
```

Review the resulting diff and run `git diff --check` before committing.

## Quick manual check

1. Launch in mock mode and verify the watchlist shows prices and daily changes.
2. Search for a sample stock, add it, then remove it.
3. Change the sort option and direction; relaunch to verify persistence.
4. Open a stock and inspect its statistics.
5. Switch through 1D, 1W, 1M, and 1Y, including rapid switches.
6. Drag across the chart and release; verify price, date, change, and baseline behavior.
7. Check a large Dynamic Type size and VoiceOver chart selection.

The mock catalog contains AAPL, AMZN, GOOGL, META, MSFT, NVDA, and TSLA.
