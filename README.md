
# Meet Your Wellness — Starter Website (Next.js + Tailwind)

This repository contains a minimal, production-ready starter for the **Meet Your Wellness** landing site.
It includes:
- A responsive homepage built as a Next.js page (pages/index.jsx)
- Tailwind CSS configuration
- A lightweight client-side Health Analyzer (BMI + simple TDEE)
- SEO-friendly meta tags and copy

## How to use

1. Install dependencies:
   ```bash
   npm install
   # or
   yarn
   ```

2. Run the dev server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

3. Open http://localhost:3000

## Production
Recommended deployment: Vercel (zero-configuration for Next.js) or Netlify (with Next adapter). Use image optimization (Next/Image) and a CDN for best performance.

## Notes
- Replace placeholder images in `/public` with your real images.
- Update social links and contact details in `pages/index.jsx`.
- The repo is intentionally minimal: no analytics or heavy libraries included — add after testing.

