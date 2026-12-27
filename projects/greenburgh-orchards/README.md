# Greenburgh Orchards

[Visit the storefront](https://greenburgh-orchards.kremlindog.chatgpt.site/)

I wanted someone looking through the collection to notice the smaller details in the artwork. One example is the sheep illustration on the Verger Neigeux Tee.

## Explore the collection

Open the Verger Neigeux Tee, choose a size and add it to the basket. You can review the subtotal and order summary at checkout. Pieces marked as design previews aren’t available to order.

The store accepts real orders and newsletter signups. If you’re just exploring, stop before submitting either form. Payment is arranged separately.

## Source map

- `app/Storefront.tsx`: shared storefront, navigation, product dialogs, and basket.
- `app/products.ts`: product definitions.
- `app/checkout/`: checkout interface and validation.
- `app/api/orders/route.ts`: order normalization and persistence.
- `app/shop.css`: storefront presentation and responsive layouts.
- `public/`: project artwork and product images.

## Stack

React, TypeScript, Vinext/Next.js routing, Cloudflare Workers, Drizzle, D1, and R2.

## Local setup

Requires Node.js 22.13 or newer. From this project directory:

```sh
npm ci
npm run dev
```

Build with `npm run build`. The local configuration in `.openai/hosting.json` names the storage bindings without connecting to the hosted store.

## Service configuration

Order and subscription endpoints require initialized D1 tables. Moodboard storage also uses R2. The schemas and migrations are included here. Customer records and uploaded files are private.
