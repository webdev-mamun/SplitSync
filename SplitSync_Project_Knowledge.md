# SplitSync — Project Knowledge Base

This document is the source of truth for the SplitSync Shopify app. It should be attached as Project Knowledge so Claude can answer questions about this app accurately — including from people (e.g. a PM) who weren't in the original design conversation. Decisions below are settled unless marked otherwise; anything under "Open / Not Yet Decided" has not been agreed and should not be answered as if it were.

## What SplitSync Is

A Shopify app that splits a multi-option product into separate standalone products, and can combine previously-split products back into a single listing. Example: a product with Color (23 values) x Size (2) x Material (2) = 92 variants. The merchant chooses which option(s) to split on, per product, per action — not a fixed mode:

- Split on Color only → 23 new products, each keeping Size x Material as its own 4 variants
- Split on Color + Size → 46 new products, each with 2 variants
- Split on all three → 92 single-variant products

Whatever options aren't chosen for splitting stay bundled as variants within each new product.

## Distribution & Stack

- Distribution: private/custom app first (for own use / clients), public Shopify App Store listing later.
- Backend: Shopify's official app scaffold. As of CLI `@shopify/create-app@4.7.0` this template is named `reactRouter`, not `remix` — Shopify moved the scaffold to React Router 7 (Remix v3 was released as React Router). Same lineage as the original decision; only the template name and router package changed. Scaffold with `npm init @shopify/app@latest -- --template reactRouter --flavor typescript`.
- Because the eventual goal is the public App Store, architecture decisions below assume the app must work for non-Plus merchants, not just Shopify Plus stores.

## Coding Tools & Standards

Both installed 2026-08-29 in the repo at `/Users/mamun/Documents/GitHub/SplitSync`.

- **Shopify AI Toolkit** (MCP): registered as a project-scoped MCP server via `.mcp.json` at the repo root (`shopify-dev-mcp` → `npx -y @shopify/dev-mcp@latest`). Claude Code will prompt to approve it the first time this repo is opened locally. This gives the coding agent live access to Shopify docs search, Liquid/GraphQL validation, and schema/API lookups during development. It does not catch logical errors (wrong data primitives, platform-constraint violations, performance issues) — still needs developer review. Note: the `shopify` CLI binary itself (for `shopify app dev`, generators, theme commands, etc.) was **not** installed — that's a separate global install (`npm install -g @shopify/cli` or Homebrew) the developer can add if/when needed; the MCP server works independently of it. Shopify also offers a plugin-based install (`claude plugin install shopify-ai-toolkit@claude-plugins-official`) as an alternative to the MCP config — the developer can run that themselves in their own terminal if preferred; it wasn't used here since it's a user-level Claude Code command, not something settable from a repo file.
- **Caveman**: all 20 skills from `JuliusBrussee/caveman` installed project-scoped for Claude Code under `.claude/skills/` (tracked in `skills-lock.json`). The core `caveman` skill is a terse-output-style convention (drops filler/articles/hedging, keeps technical accuracy, ~65% output-token reduction per its own measurement) — activates in-session when invoked (e.g. "use caveman", "/caveman"), no account needed. It intentionally stays normal prose for anything persisted outside chat (code, comments, commit messages, docs, issues/PRs). The other 19 skills are workflow aids (`caveman-commit`, `safe-refactor`, `lean-build`, `investigate-first`, `migration`, etc.) usable the same way. One skill, `caveman-setup`, wires an app's own LLM API calls through the Caveman Cloud gateway for cost/token/latency monitoring — that needs a Cave API key and gateway URL (a paid/hosted service) and was **not** set up, since SplitSync doesn't call any LLM APIs itself; revisit only if that changes.

## Storefront Linking: Plan & Theme Scope

Shopify has a **native** "Combined Listings" feature (parent/child products shown as one listing with a swatch picker), but it is **Plus/Enterprise only**. Native limits: max 60 child products, 2,000 variants total across children, up to 3 extra options on the parent, Online Store channel only (no POS, subscriptions, bundles, or nesting).

Decision: **non-Plus merchants must be supported from v1** — the app cannot rely solely on Shopify's native feature, since most App Store merchants aren't on Plus. This means building a custom storefront-linking layer: metaobjects to record which products are linked and by which option, plus a **theme app block** that overrides the product page's option picker so a swatch click navigates to the sibling product.

Theme app blocks only work on **Online Store 2.0 themes**. Decision: **support OS 2.0 only** for this storefront-linking piece. Vintage-theme merchants still get full split/combine backend functionality; they just don't get the automatic storefront swatch UI (told to upgrade their theme; no manual-snippet fallback committed for v1).

## Split Mechanics

- Merchant picks the split option(s) per product via a UI, no fixed single mode.
- Each new product created via split needs: title, handle/SEO, images, price, inventory (moved, not duplicated), SKU, and its own publish/listing status.
- **SKU**: new split variants keep the **original variant's existing SKU as-is** — no new SKU is generated.
- **Title/handle generation pattern**: NOT YET DECIDED — see Open Items below.

## Image Handling on Split

This was identified as the hardest part of a split. Shopify's variant-image link only captures one "hero" image per variant — it doesn't know which lifestyle/detail photos in the product's media list belong with that variant.

Algorithm agreed:
1. Images formally linked to a variant (the hero/swatch image) always move with that variant automatically — never ambiguous.
2. Unassigned images are auto-grouped by **position** in the media list: an image is bucketed into whichever variant-image "zone" it falls between.
3. For partial splits (e.g. splitting on Color only, where each color still has multiple sub-variants for Size/Material), a "zone" is bounded by the last variant belonging to one split-group and the first variant belonging to the next group — not by individual raw variant rows.
4. If a zone comes up empty (no images the algorithm can confidently place), the merchant is prompted directly for that specific case — not asked to review every image every time.
5. **Shared images** (size chart, packaging shot, generic brand lifestyle image that doesn't belong to one color) are handled via the same grouping UI — merchant can mark them for one, several, or all resulting products.

**Review flow**: the app always shows a **full preview screen** (every new product's images, titles, variants) before executing any split, with ambiguous image groupings flagged there for a quick manual fix. Nothing is created until the merchant confirms the preview.

## Combine Mechanics

Decision: **combine only reverses splits this app already tracked** — it does not support merging arbitrary/unrelated products the app has no history for. This was a deliberate scope decision to avoid building conflict-resolution logic (mismatched options, prices, structures) for arbitrary merges. Because the app's own database already knows the exact mapping from a tracked split, combine can just replay that mapping in reverse.

## Original Product Handling After a Split (Overselling Safeguard)

- The original (pre-split) product is **never touched automatically** — no auto-archive, no auto-unpublish, no auto-delete.
- Newly created split products are **unlisted/draft by default** — not auto-published. This is what actually prevents overselling: nothing new goes live automatically, so there's no window where the same stock is sellable in two places.
- The app provides an explicit merchant action — **"unlist original product, activate split products"** — as the intended cutover step when the merchant is ready.
- If a merchant deliberately activates split products while leaving the original active too (bypassing the suggested cutover), the app does **not block it** — it shows an **overselling-risk warning** and lets them proceed.

## App Name: SplitSync

Chosen after evaluating five candidates (SplitSync, SwatchLink, ForkList, TwinList, VariantForge) against the Shopify App Store's naming rules and the competitive landscape.

**Shopify App Store naming constraints** (current, from Shopify's requirement 4.1.2 and app listing docs):
- App names are capped at 30 characters.
- The name must start with a distinctive brand identifier — not a generic keyword string — and must not be confusable with another app, developer, or a Shopify product (so naming it literally "Combined Listings [something]" risks confusion with Shopify's own native feature of that name).

**Competitive landscape** (existing apps in this category, for reference): SA Variants: Combined Listings, Rubik Combined Listings Swatch, G: Combined Listings & Variant (Grouptify), LinkedOption Combined Listings, Color Swatch King: Variants. Nearly all of them stuff "Combined Listings" or "Swatch" into the name for App Store search relevance — a deliberate, proven pattern in this niche, but it also means a name using only those keywords looks like a clone.

**Why SplitSync**: it's unused (no collision found), fits comfortably under the 30-character cap with room for a subtitle (e.g. "SplitSync: Split & Combine" = 26 characters), and — unlike every competitor name — it encodes the app's actual differentiator: safe, inventory-aware splitting/combining with no overselling and no duplicated stock (the "Sync" in the name), not just the visible swatch-picker feature everyone else markets on.

Runner-up: ForkList (distinct, but the "fork" metaphor needs more explanation for non-technical merchants). SwatchLink was explicitly rejected — it reads as too similar to existing competitor names and would work against, not for, differentiation.

## Key Shopify Platform Facts Referenced During Design

- Product variant limit: 2,048 per product (increased from 100, effective October 15, 2025).
- Native Combined Listings (Plus/Enterprise only): max 60 child products, 2,000 variants total across children, up to 3 extra options on the parent product, Online Store channel only — no POS, third-party channels, subscriptions, bundles, or nesting inside another combined listing.
- Theme app blocks (used for the custom non-Plus storefront linking) require Online Store 2.0 themes.

## Open / Not Yet Decided

These have come up but have **no agreed answer yet** — flag them as open if asked, don't infer a decision:

- Title and handle/SEO generation pattern for new split products (only the SKU behavior — reuse the original variant's SKU as-is — has been confirmed).
- How third-party app data (product reviews from apps like Judge.me/Loox, UGC, analytics tied to product ID) is handled when a product is split — left orphaned, migrated, or out of scope for v1.
- Background job / progress UX for batch product creation (splitting into dozens of products means many rate-limited Admin API calls) — needs a resumable job design, but the merchant-facing UX for it hasn't been specified.
- Exact database schema for tracking split/combine group relationships (agreed conceptually that the app must mirror this in its own DB via Prisma, not rely on Shopify metafields alone as source of truth — schema itself not designed yet). Database engine also not yet formally settled — Postgres has been discussed as the likely choice (multi-tenant App Store distribution, concurrent writes, JSONB for split/combine mapping data) but has not been locked in as a decision.
- Pricing model for the eventual App Store listing.
- App Store listing copy, screenshots, category placement, and full marketing positioning beyond the name itself.
- Whether split will ever support selecting specific option **values** to split off (e.g. split only "Red" and "Blue" but leave other colors bundled) rather than always splitting on a whole option — current design assumes whole-option splitting only, based on how the feature was originally described, but this has not been explicitly confirmed or ruled out.
