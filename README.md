# News Dash

A free, open-source TradingView indicator that detects news-driven market events by identifying simultaneous volume and price range anomalies.

## What it does

News Dash flags candles where:
- Volume exceeds the recent average by a configurable multiplier (default 3x)
- Price range exceeds the recent average true range by a configurable multiplier (default 2.5x)

When both conditions trigger on the same bar, the indicator marks it as a likely news event with a visual label and updates a "News Risk" status table.

## Why it's useful

Most retail indicators ignore news context, leading to false signals during volatile post-news price action. News Dash helps traders:
- Avoid entering positions during unreliable post-news bars
- Tighten risk management after detected events
- Backtest the impact of news on existing strategies

## Installation

1. Open TradingView, click "Pine Editor"
2. Paste the contents of `news-dash.pine`
3. Click "Save" then "Add to Chart"

## Configuration

| Input | Default | Description |
|-------|---------|-------------|
| Volume Spike Threshold | 3.0 | Multiplier above average volume to flag a spike |
| Range Spike Threshold | 2.5 | Multiplier above ATR to flag a range expansion |
| Lookback Period | 80 | Number of bars to calculate baseline averages |

## License

MIT
