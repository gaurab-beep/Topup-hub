# TopUp Hub

A single-file demo storefront for game top-ups, PC/mobile games and streaming subscriptions (prices in NPR).

## Features
- Storefront: Game Top-ups, Buy Games (PC / Mobile filter), Subscriptions, search, light/dark theme
- Cart, checkout, payment QR screen, order tracking, email links (mailto)
- Admin panel at `#admin`: dashboard, order status, price editor, add/delete products (with image icons)

## Run it
Open `index.html` in a browser. No build step.

## Host it free on GitHub Pages
Repo -> Settings -> Pages -> Source: "Deploy from a branch" -> Branch: `main`, folder `/ (root)` -> Save.

## Configure (top of the `<script>`)
- `RATE` – NPR per 1 USD
- `SUPPORT` – support email address
- `MERCHANT` – your business name / merchant ID for the payment QR
- `ADMIN_EMAILS` – extra admin emails

## Important limits (demo)
- Orders, prices and added products are stored in each visitor's own browser (`localStorage`), not on a server.
- The admin email sign-in uses the Claude artifact runtime (`claude.use('user')`). It does **not** work on GitHub Pages. For a real site, add a backend with proper authentication.
- The payment QR is a placeholder and no real payment is taken. Real payments need a gateway (eSewa, Khalti, ConnectIPS, ...) and a server.
- Emails are `mailto:` links; automatic emails need a server and an email service.

## Next step
A Node.js backend (database, login, payment verification, email) so orders, products and admin are shared across devices.
