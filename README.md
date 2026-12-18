# Etherwatch

Live Ethereum market dashboard, published with GitHub Pages.

- **Website:** https://chezzpro123.github.io/ETHERwatch/
- **GitHub repository:** https://github.com/Chezzpro123/ETHERwatch

The repository and Pages site are public, so anyone with the URL can view them. The reference holding calculator is stored only in the browser's local storage; it is not sent to an exchange or saved in this repository.

## Dashboard

- ETH/USD price, 24-hour range, and Coinbase exchange volume
- Resizable price and volume chart with line or OHLC bar modes, wheel/button zoom, and drag panning: 15m, 1d, 1w, 1m, 3m, 1y, and 2y; chart style and height are saved in this browser
- ETH/BTC spot rate
- Estimated ETH market cap, total supply, net daily issuance rate, and validator stake
- Ethereum DeFi TVL, network fees, DEX volume, and base fee
- Reference holding calculator using the ETH amount and average buy price entered by you, with USD or PHP display

## Data sources and refresh cadence

- Coinbase Exchange public API: ETH/USD, ETH/BTC, BTC/USD, market stats, and candles. Quotes refresh every minute; the selected chart refreshes every five minutes.
- DeFiLlama public API: Ethereum DeFi TVL, fees, and DEX volume. These metrics refresh every five minutes.
- [ETHWatch snapshot](https://data.ethwatch.org/snapshot.json): total supply, net daily issuance rate, staked ETH, and base fee. It refreshes every 15 minutes. The dashboard shows a metric only when ETHWatch marks its source live or fallback and its timestamp is under one hour old.
- [Frankfurter](https://frankfurter.dev/): USD/PHP reference exchange rate for the holding calculator. It refreshes hourly; rates are reference rates and may be delayed, rather than a live trading quote.

ETHWatch data is attributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The market-cap estimate is calculated here by multiplying Coinbase's spot price by ETHWatch's total supply.

The 1y and 2y charts use daily candles. Longer ranges are loaded in chunks because the exchange candle API limits the number of candles per request. The transfer gas-cost figure is a base-fee-only estimate for a 21,000-gas transfer; it excludes the priority tip.

Switching the holding currency converts the entered average buy price using the displayed USD/PHP reference rate. The ETH spot chart and headline market data remain in USD.

## Run locally

Open `index.html` in a browser. The page uses public APIs and needs an internet connection for live values.
