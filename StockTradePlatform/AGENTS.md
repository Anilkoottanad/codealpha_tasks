# AGENTS.md

## Architecture
- Static site, no build step. `netlify.toml` publishes `public/`.
- `public/index.html` is the whole app: markup, styles (CSS custom properties for light/dark themes) and the simulator script are inline.
- All state (users, holdings, orders, transactions, watchlist, theme) lives in `localStorage` on the client. There is no backend.

## Conventions
- Keep the app as a single file unless a change clearly needs more; edit in place rather than rewriting.
- Preserve existing accessibility hooks: labelled form controls, `role="status"` / `aria-live` regions, `aria-current` on nav tabs, `aria-expanded` on the user menu, and `aria-label`s on icon buttons and charts.

## Notes
- The original upload is the source of `public/index.html`; a meta description was added for search engines and link previews.
- If shared, cross-device accounts are ever needed, that requires a backend (Netlify Functions + Netlify Database) and real authentication (Netlify Identity) in place of the localStorage login.
