# Etherwatch

Live Ethereum market dashboard, published with GitHub Pages.

- **Website:** https://chezzpro123.github.io/ETHERwatch/
- **GitHub repository:** https://github.com/Chezzpro123/ETHERwatch

The repository and Pages site are public, so anyone with the URL can view them. The reference holding calculator is stored only in the browser's local storage; it is not sent to an exchange or saved in this repository.

## Dashboard

- Coinbase ETH/USD price, 24-hour range, and exchange volume, displayed in USD or PHP
- USD/PHP display switch beside the update timestamp. Fiat-denominated dashboard values, the chart axis and tooltip, network money metrics, and the reference holding follow the selected display currency.
- Resizable price and volume chart with line or OHLC bar modes, wheel/button zoom, and drag panning. The Live update mode shows a rolling 15-minute view and is the only mode with the trend estimate; historical ranges are 15m, 1d, 1w, 1m, 3m, 1y, and 2y. Chart style and height are saved in this browser.
- ETH/BTC spot rate
- Estimated ETH market cap, total supply, net daily issuance rate, and validator stake
- Ethereum DeFi TVL, network fees, DEX volume, and base fee
- Reference holding calculator using the ETH amount and average buy price entered by you, displayed in the selected dashboard currency
- Coinbase WebSocket ETH-USD trade updates as trades occur, with a REST fallback if the stream disconnects
- An experimental, low-confidence trend extrapolation under the chart in Live update mode. It projects recent price history over the next 10 minutes; it does not use news sentiment and is not a reliable price prediction.

## Data sources and refresh cadence

- Coinbase Exchange public API: ETH/USD, ETH/BTC, BTC/USD, market stats, candles, and the public ETH-USD WebSocket ticker. The headline ETH price updates as Coinbase trade messages arrive. REST stats refresh every minute; the selected chart history refreshes every five minutes. The ticker is trade-triggered, not a guaranteed fixed one-second quote.
- DeFiLlama public API: Ethereum DeFi TVL, fees, and DEX volume. These metrics refresh every five minutes.
- [ETHWatch snapshot](https://data.ethwatch.org/snapshot.json): total supply, net daily issuance rate, staked ETH, and base fee. It refreshes every 15 minutes. The dashboard shows a metric only when ETHWatch marks its source live or fallback and its timestamp is under one hour old.
- [Frankfurter](https://frankfurter.dev/): USD/PHP reference exchange rate for dashboard currency conversion. It refreshes hourly; rates are reference rates and may be delayed, rather than a live trading quote.

ETHWatch data is attributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The market-cap estimate is calculated here by multiplying Coinbase's spot price by ETHWatch's total supply.

The 1y and 2y charts use daily candles. Longer ranges are loaded in chunks because the exchange candle API limits the number of candles per request. The transfer gas-cost figure is a base-fee-only estimate for a 21,000-gas transfer; it excludes the priority tip.

The chart overlay uses a damped linear trend fit to recent log prices, with a per-range cap. It is a simple display experiment, not machine learning, does not incorporate news, and should not be used to make financial decisions. Real market moves can differ sharply or reverse direction.

The Coinbase source prices remain in USD. Selecting PHP converts fiat display values with the dated Frankfurter reference rate; ETH amounts, volume, gwei, and the ETH/BTC ratio retain their native units. The reference holding's average buy price is converted when the display currency changes.

## Run locally

Open `index.html` in a browser. The page uses public APIs and needs an internet connection for live values.
