# BEANBASE

A nutritional analysis site ranking beans and lentils. Built as a Cloudflare Worker.

## Setup

1. Install dependencies: `npm install`
2. Run locally: `npm run dev`
3. Deploy to Cloudflare: `npm run deploy`

## Project Structure

- `src/index.html` — The full site HTML (single-page app)
- `src/worker.js` — Cloudflare Worker that serves the HTML
- `wrangler.toml` — Cloudflare Workers configuration
