# NYSE Factor Radar

I built NYSE Factor Radar to answer a question: Would the same stocks stand out if I put more weight on profitability than on valuation?

The dashboard ranks NYSE stocks using seven factors. Value combines price-to-earnings and price-to-book ratios. Quality uses return on equity as a measure of profitability. Changing the weights lets me see how much a company’s ranking depends on the way I screen for stocks.

[Open dashboard](https://aiinnov8er.com/)

## Two-minute walkthrough

1. Choose **Real Estate** from the sector menu and note the top three companies in the balanced model.
2. Increase **Value** to 100 and lower **Quality** to 25. Leave the other weights alone.
3. Reverse those two weights. Which companies still appear in the top three?
4. Search for one of the original tickers to find its score under the new weights.

**About the data:** The demo uses a July 3, 2026 snapshot. Prices and rankings don’t update in real time.

## Local web preview

From this folder, run:

```sh
python3 server.py
```

Open the address printed by the server. The app supports a local data fallback when external quotes are unavailable. For the optional Node API, install dependencies with `npm ci` and run `npm run api:start`.

## Source map

- `app.js`: factor models, scoring, controls, and rendering.
- `real-data.js`: bundled snapshot.
- `index.html` and `styles.css`: dashboard structure and presentation.
- `api/`: quote service and local development server.
- `electron/`: desktop wrapper.

## Stack

JavaScript, HTML, CSS, Node.js, Python development server, and an optional Electron wrapper. Mobile wrappers are omitted from this portfolio selection.

## Data limits

Quote availability depends on upstream providers and may be delayed or blocked. Factor scores demonstrate the implemented model, not validated investment performance.
