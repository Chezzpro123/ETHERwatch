# Etherwatch

A local Ethereum market dashboard. Open `index.html` in a browser. It uses live public market and Ethereum network APIs; no sample market prices or wallet connection are used.

## Dashboard

- ETH/USD price, 24-hour range, and Coinbase exchange volume
- Price and volume chart: 15m, 1d, 1w, 1m, 3m, 1y, and 2y, with the selected range's price change
- ETH/BTC spot rate
- Estimated ETH market cap, total supply, 24-hour net issuance, and active stake
- Ethereum DeFi TVL, network fees, DEX volume, and latest block base fee
- A reference holding calculator using an ETH amount and average buy price entered by you

The reference holding is stored in this browser's local storage. It is not sent to an exchange or saved in the Git repository. Use **Clear** to remove it.

## Data sources and refresh cadence

- Coinbase Exchange public API: ETH/USD price and candles, 24-hour stats, ETH/BTC, and BTC/USD. Quote and stats refresh every minute; the selected chart refreshes every five minutes.
- DeFiLlama free API: Ethereum DeFi TVL, chain fees, and DEX volume. These metrics refresh every five minutes and may have a different update delay than exchange prices.
- ETH Supply public API: total supply, staking, 24-hour issuance/burn, and latest block base fee. The estimated market cap multiplies the Coinbase spot price by this total supply.

The 1y and 2y charts use daily candles. The exchange's candle API limits each request, so longer ranges are loaded in chunks. The gas-cost figure is a base-fee-only floor for a 21,000-gas transfer; it excludes the priority tip. If a feed is unavailable, that metric stays blank and can be retried by refreshing the page.

## Local Git

This folder is prepared as its own Git repository. The intended GitHub visibility is **private** to match a local personal dashboard.

