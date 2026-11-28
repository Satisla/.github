# Satisla

**Modern E-Commerce Infrastructure & AI Commerce Platform** — built with Next.js, TypeScript, and PostgreSQL.

[Website](https://satisla.com) · [Open Source Repositories](https://github.com/orgs/Satisla/repositories)

---

## Open Source Ecosystem

| Repository | Description |
|---|---|
| [`create-satisla-storefront`](https://github.com/Satisla/create-satisla-storefront) | CLI scaffolder (`npx create-satisla-storefront`) for spinning up a Next.js App Router headless storefront connected to any Satisla store. |
| [`turkey-locations-json`](https://github.com/Satisla/turkey-locations-json) | Zero-dependency offline dataset & TypeScript helpers for all 81 Turkish provinces, 973 districts, and 31,947 neighborhoods (419 KB). |
| [`satisla-sdk`](https://github.com/Satisla/satisla-sdk) | Official zero-dependency TypeScript/Node.js SDK for the Satisla Public REST API (`/api/v1`) and webhook verification. |
| [`satisla-mcp`](https://github.com/Satisla/satisla-mcp) | Official Model Context Protocol (MCP) server connecting AI agents (Claude, Cursor, Antigravity) to live Satisla storefronts. |
| [`ecommerce-geo-kit`](https://github.com/Satisla/ecommerce-geo-kit) | Toolkit for E-Commerce GEO: Google AI Overviews, Query Fan-Out FAQs, `Product` / `FAQPage` JSON-LD, and `/llms.txt`. |
| [`satisla-skills`](https://github.com/Satisla/satisla-skills) | Official `SKILL.md` guides for AI coding agents building themes, integrations, and GEO-optimized storefronts on Satisla. |

## For Developers & Agencies

- **Public REST API (`/api/v1`):** Sync ERP catalogs, atomic variant stock, and order fulfillment with full TypeScript support via `@satisla/sdk`.
- **AI-Native Storefronts:** Every Satisla store exposes `/llms.txt`, `/openapi.json`, `/api/storefront/mcp`, and 1:1 SSR `Product` + `FAQPage` structured data out of the box.
- **Zero-Bloat Performance:** Offline Turkish address data, server-side Meta CAPI / GA4 tracking, and edge-cached storefront delivery.
