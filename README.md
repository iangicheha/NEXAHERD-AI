# NexaHerd AI Website

NexaHerd AI marketing and product demo site for smart livestock monitoring.

## Pages

- `index.html` - Main landing page with scroll-based product sections:
  - EarTag
  - Tower
  - App
  - Intelligence
- `login.html` - Login page for Intelligence access
- `intelligence-dashboard.html` - Herd intelligence dashboard

## Login Credentials

- Email: `livestock`
- Password: `livestock`

## Local Run

This is a static website (no build step required). You can open `index.html` directly in a browser, or serve with any static server.

Example (Node):

```bash
npx serve .
```

## Deploy To Vercel

From project root:

```bash
vercel --prod --yes
```

Vercel deploys this as a static site and returns a public URL.
