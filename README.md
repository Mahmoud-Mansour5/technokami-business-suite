# TechnoKami — business management demo

A responsive demo of a small-business management system: a dashboard, a point of sale, inventory and
invoice records, sharing one layout and one visual language.

**Live:** https://technokami-business-suite.vercel.app

![TechnoKami](preview-technokami-business-suite.png)

## Pages

- **Dashboard** — headline numbers, recent activity, quick links into the other pages.
- **POS** — product picker, running cart, totals and a checkout step.
- **Inventory** — stock table with quantities, prices and status.
- **Invoice records** — a filterable list of past invoices.

## Stack

HTML, Tailwind CSS and vanilla JavaScript, built with Vite (`dist/` holds the production build).
No backend: the data is in the pages.

## Run it

```bash
npm install
npm run dev
```

Or open `dist/index.html` for the built version.

## Files

```
index.html, pos.html, inventory.html, invoices.html   the pages
dist/                                                production build
logo.jpg                                             brand mark
```
