# Baywatch Golf Range Finder

[Try Baywatch](https://tcrose18.github.io/web-portfolio/baywatch/)

The closest driving range isn’t always the one where I’ll get to hit a ball first. I wanted to see how my options would change if I ruled out the ranges that were full before looking at distance.

## Compare nearby ranges

Select **Under 5 mi**, then turn on **Available now**. Switch between the list and map to see which ranges are left. You can also search by town and compare amenities.

The demo uses sample data and an illustrative map. It doesn’t request your location or check live availability.

## Source

- `App.tsx`: visitor interface, filters, search, saved state, and map/list views.
- `style.css`: visitor interface styling and responsive layout.
- `main.tsx`: React entry point.
- `vite.config.mjs`: static build configuration.

## Local setup

Requires Node.js 22.13 or newer.

```sh
npm install
npm run build
python3 -m http.server 8000 --directory ../../docs
```

Visit `http://localhost:8000/baywatch/`. The build writes static files to `docs/baywatch/` at the repository root.
