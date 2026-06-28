# PajeeSEO.online — GitHub + Vercel SEO Tool

This folder is ready for GitHub and Vercel deployment.

## Files

- `index.html` — frontend sales + SEO audit tool
- `api/seo.js` — Vercel serverless backend
- `assets/` — logo and favicon
- `vercel.json` — Vercel configuration
- `.env.example` — environment variable names

## Vercel Environment Variables

Add these in Vercel Project Settings → Environment Variables:

```txt
PAGESPEED_API_KEY
GOOGLE_CSE_API_KEY
GOOGLE_CSE_ID
```

## Test Backend

After deployment, open:

```txt
https://your-domain.vercel.app/api/seo?action=health
```

Expected response:

```json
{"ok":true,"backend":true}
```

## Notes

- PageSpeed uses Google PageSpeed Insights.
- Keyword ranking and visibility use Google Custom Search JSON API.
- Website audit fetches HTML, robots.txt and sitemap.xml from the serverless backend.
- Exact traffic and historical top keywords require Google Search Console API access. This version uses public organic visibility signals instead of fake traffic numbers.
