# Perth Turf — Next.js SSR/SSG SEO Rebuild

This is a full rebuild of the Lovable/Vite client-rendered site into a Next.js App Router project designed for stronger crawlability, static rendering and Perth-focused local SEO.

## What changed

- Rebuilt as Next.js App Router instead of Vite/React Router CSR.
- Added static/SSG route generation for Perth SEO pages.
- Added dynamic metadata per page.
- Added canonical URLs.
- Added XML sitemap generation at `/sitemap.xml`.
- Added robots generation at `/robots.txt`.
- Added LocalBusiness, Service, Product and FAQ structured data.
- Added Perth keyword landing pages.
- Added suburb/location landing pages.
- Added turf variety landing pages.
- Added service pages for delivery, installation and ground preparation.
- Reduced dependency load compared with the original Lovable build.
- Production build tested successfully.

## Build result

`npm run build` completed successfully and generated 45 static/SSG pages.

## Commands

```bash
npm install
npm run dev
npm run build
npm run start
```

## Deployment

Deploy to Vercel as a Next.js project. Set the production domain to your Perth turf domain, then update `lib/site.ts` if the domain, email or phone number changes.

## Important next steps

- Connect the quote/contact form to email, CRM, Resend, or your preferred backend.
- Replace placeholder Perth Turf contact email if needed.
- Add real business address/service-area details where appropriate.
- Add real customer reviews and before/after project photos.
- Submit `/sitemap.xml` in Google Search Console after deployment.
- Create/optimise Google Business Profile and link it to the website.
