# Muhammad Ahmad — portfolio

A static React/Vite portfolio. All biographical details, learning areas, planned projects and the empty certifications list are in `src/data.js`. No contact form or analytics are included.

## Run locally

```
npm install
npm run dev
npm run build
npm run preview
```

## Editing & privacy

Edit `src/data.js` to update the profile and projects. Set `showPhone` to `false` **and remove the phone and phoneUrl values from the file before building** if the number must remain private: this frontend configuration is bundled into public JavaScript regardless of visibility. The supplied number is public when enabled and may be indexed or scraped. Add only verified credentials and real links. Do not add secrets to frontend code. The 3D scene uses lazy-loaded Three.js; minimal mode and reduced-motion settings use the static visual.

## Deployment

For Vercel, import the repository and select Vite; build command `npm run build`, output directory `dist`. The included `vercel.json` provides baseline security headers; validate them on your production domain, then enable HSTS when HTTPS is confirmed. Other static hosts can serve the build output, but require their own header configuration. Add a canonical URL, robots.txt and sitemap once a final domain is known.

## Verification

The production build was run in the workspace. Browser/device, accessibility, WebGL failure, sustained-performance, and security audits were not performed; test these before publication. Quality modes use a simplified scene for Auto, Balanced and Cinematic, and the static fallback for Minimal; adaptive performance scaling is not implemented.
