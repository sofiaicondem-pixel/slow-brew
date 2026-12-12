# SLOW BREW – Landing page

Landing page (in German) for a Mexican roasted coffee from Xochicoatlán, Hidalgo, aimed at the German market.
It is a static site: no build step is needed.

## Structure
- `index.html`: the page (React 18 UMD + Three.js r128 + GSAP/ScrollTrigger + Lenis)
- `vendor/`: JS libraries served locally, so no third-party CDN is contacted (GDPR)
- `fonts/`: Archivo and Manrope fonts served locally, instead of loading them from Google Fonts (GDPR)
- `img/`: product photo and logo

## Run locally
```
npx serve .
```

## Deploy
Hosted on Vercel; each push to `main` publishes the site.
