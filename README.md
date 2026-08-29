# SplitSync

A Shopify app that splits a multi-option product into separate standalone products, and combines
previously-split products back into a single listing.

The merchant chooses which option(s) to split on, per product, per action — it isn't a fixed mode.
For a product with Color (23) × Size (2) × Material (2) = 92 variants:

| Split on | Result |
| --- | --- |
| Color | 23 products, each keeping Size × Material as 4 variants |
| Color + Size | 46 products, each with 2 variants |
| All three | 92 single-variant products |

Options not selected for splitting stay bundled as variants inside each new product.

## Status

**Pre-alpha.** The app is scaffolded but no SplitSync feature code is written yet — what's here is
Shopify's React Router template plus the design documentation. Several architectural decisions are
still open (see below).

## Why it exists

Shopify has a native Combined Listings feature, but it's Plus/Enterprise only, and it caps out at
60 child products and 2,000 variants across them. SplitSync targets non-Plus merchants from day
one, which means a custom storefront-linking layer rather than relying on the native feature.

The differentiator is inventory safety: splitting moves stock rather than duplicating it, new
products stay in draft until an explicit cutover, and the original product is never modified
automatically. That's the "Sync" half of the name.

## Stack

- Shopify's official app scaffold — the `reactRouter` template (React Router 7; formerly the Remix
  template, renamed after Remix v3 shipped as React Router)
- Prisma for the app's own database, which is the source of truth for split/combine group
  relationships rather than Shopify metafields
- Metaobjects plus a theme app block for storefront swatch linking (Online Store 2.0 themes only)

## Setup

Requires Node 20+ and the Shopify CLI.

```shell
npm install
shopify app dev
```

See [`docs/TEMPLATE_README.md`](docs/TEMPLATE_README.md) for the upstream template's full setup,
deployment, and troubleshooting notes.

## Documentation

[`SplitSync_Project_Knowledge.md`](SplitSync_Project_Knowledge.md) is the source of truth for
architecture and product decisions — split mechanics, the image-grouping algorithm, combine scope,
and the overselling safeguards. Read it before non-trivial work rather than re-deriving decisions
it already settles.

Its "Open / Not Yet Decided" section lists what genuinely hasn't been agreed yet, including the
database schema and engine, title/handle generation, and the batch-job progress UX. Those are open
questions, not gaps to fill in silently.

## Distribution

Private/custom app first, public Shopify App Store listing later. Architecture assumes non-Plus
merchants throughout.
