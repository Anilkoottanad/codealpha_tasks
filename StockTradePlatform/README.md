# Stock Trade PlatForm

A browser-based stock trading simulator. Visitors can create a local account (or continue as a demo trader), watch a simulated live market, place market, limit and stop-loss orders with virtual cash, track their portfolio and asset allocation, and export their trade history as CSV.

## Technology

- A single self-contained HTML page (`public/index.html`) with inline CSS and JavaScript — no framework and no build step.
- Accounts, portfolios and trade history are stored in the visitor's browser (`localStorage`), so each visitor's data stays on their own device.
- Hosted on Netlify as a static site (`netlify.toml` publishes the `public` folder).

## Run locally

Open `public/index.html` in a browser, or serve the folder with any static server, for example:

```bash
npx serve public
```
