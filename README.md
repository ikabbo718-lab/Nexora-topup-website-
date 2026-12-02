# NEXORA — Game Top-up & Digital Store

A mobile-first static storefront starter for a Bangladesh-focused digital store. Built with plain HTML, CSS and JavaScript; no build step or framework required.

## Run locally
1. Download and unzip this project.
2. Open `index.html` in a modern browser. For a local server, run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Customize before publishing
- Rename **NEXORA** in `index.html`, page metadata and footer to your real store name.
- Edit the `CONFIG` object at the top of `app.js` with your WhatsApp number (international digits only), Telegram, Facebook and YouTube URLs.
- Update product names, package prices and descriptions in the `products` array in `app.js`.
- Replace sample order activity, reviews, tutorial placeholder and policy placeholders with real, authorized content.
- Add your own support hours and email.
- Add a real YouTube embed only after you have the video URL.

## Deploy to GitHub Pages
1. Create a GitHub repository.
2. Upload **all files and folders** from this project to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear. Add a custom domain later if desired.

## Important: production work still required
This is a front-end starter/demo, **not a production commerce system**:
- Checkout stores demo orders only in the visitor's browser `localStorage`. No real payment is collected and no digital goods are delivered.
- Login/register buttons are visual demo flows only. Do not collect real passwords with this version.
- There is no secure admin panel, shared order database, user wallet, server-side order processing, Google OAuth, or payment gateway integration.
- Never ask customers to send PINs, OTPs, passwords or full payment credentials. Use official merchant payment APIs and server-side verification; never trust a transaction ID typed into a browser form.
- Before taking orders, build a backend (for example, a managed database + serverless functions), authentication, admin role permissions, payment verification, audit logs, order notifications, rate limiting, backups and privacy/security controls.
- Confirm that each product/service is authorized by its provider and complies with the relevant platform terms. Avoid fake engagement or services that violate platform rules.

## Suggested production architecture
- Frontend: this static site (or migrate to a framework later).
- Backend/API: server-side functions with input validation and authorization.
- Database: products, users, orders, payment references, order status and audit events.
- Authentication: trusted provider with secure sessions and optional Google sign-in.
- Payments: official merchant integrations for bKash/Nagad/Rocket where available; verify callbacks server-side.
- Admin: protected routes and server-enforced roles. Never rely on hiding an admin button in frontend code.

## File map
- `index.html` — page structure, SEO metadata, placeholders
- `styles.css` — responsive dark/neon theme
- `app.js` — product catalogue, search, demo order modal, sample order feed
- `favicon.svg` — editable favicon placeholder
