# Habebe Store

The storefront of habebe.store, an online shop with many kinds of products in one place. It is a headless Shopify store: Shopify keeps the products, cart and checkout, and this code is the site customers see.

## What's in it

- **Home page** with a hero slider, category banners, best sellers, reviews and FAQs
- **Collections and products**, with filters, variants and prices
- **Search** with suggestions as you type
- **Cart**, handing over to Shopify's checkout, with discount links
- **Customer accounts**: orders, profile and addresses
- **Blog, contact, policy and terms pages**, plus a sitemap and `robots.txt`

## Run it

You need Node 18 or newer and a Shopify store with the Hydrogen sales channel.

```bash
git clone https://github.com/IBahaaaldin/habebe_store-.git
cd habebe_store-
npm install
```

Create a `.env` file in the project folder. It is ignored by Git, so keep your keys there and nowhere else:

```bash
SESSION_SECRET=any-long-random-text
PUBLIC_STORE_DOMAIN=your-store.myshopify.com
PUBLIC_STOREFRONT_API_TOKEN=
PUBLIC_STOREFRONT_ID=
PUBLIC_CHECKOUT_DOMAIN=
# Only for customer accounts
PUBLIC_CUSTOMER_ACCOUNT_API_CLIENT_ID=
PUBLIC_CUSTOMER_ACCOUNT_API_URL=
```

Then start it with `npm run dev` and open `http://localhost:3003`.

Customer accounts also need a public address while you develop. Shopify explains it in [its setup guide](https://shopify.dev/docs/custom-storefronts/building-with-the-customer-account-api/hydrogen#step-1-set-up-a-public-domain-for-local-development).

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the site on port 3003 and updates the generated types |
| `npm run build` | Builds for production |
| `npm run preview` | Builds, then serves the result |
| `npm run lint` | Runs ESLint |
| `npm run typecheck` | Checks the types |
| `npm run deploy` | Deploys to Shopify Oxygen |

## Project structure

```text
app/
  routes/            One file per page
  components/        Header, cart, product and search parts from the Hydrogen starter
  components/MINE/   The store's own sections: hero, banners, reviews, FAQs, footer
  graphql/           Queries for the Shopify APIs
  lib/               Session, context and search helpers
  styles/
public/              Images, fonts and payment icons
server.ts            Server entry point
```

## Built with

Shopify Hydrogen, React 18, React Router 7, TypeScript, Vite, Tailwind CSS and Framer Motion. It started from Shopify's Hydrogen skeleton template.
