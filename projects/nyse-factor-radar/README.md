# NYSE Factor Radar

[Explore the dashboard](https://aiinnov8er.com/)

When I compare two companies, I’m just as interested in why one ranks higher as I am in the ranking itself. In this model, I use price-to-earnings and price-to-book ratios to measure value and return on equity to measure profitability.

## A comparison to try

1. Select **Real Estate** and note the top three companies under **Balanced Multi-Factor**.
2. Set **Value** to 100 and **Quality** to 25. Keep the other five weights the same.
3. Reverse those two weights. Which companies still make the top three?

I’d start my research with the companies that moved the most. What made a company stand out under one set of assumptions but not the other?

The demo uses a July 3, 2026 snapshot. The scores show how the model ranks stocks, not how those stocks have performed since.

## Run locally

From this folder, run:

```sh
python3 server.py
```

Open the address printed by the server. The app uses the bundled data if it can’t get external quotes. To try the optional Node API, run `npm ci` followed by `npm run api:start`.

## Source map

- `app.js`: factor models, scoring, controls, and rendering.
- `real-data.js`: bundled snapshot.
- `index.html` and `styles.css`: dashboard structure and presentation.
- `api/`: quote service and local development server.
- `electron/`: desktop wrapper.
