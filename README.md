# 🌊 Ocean Currents, Gyres & the Great Pacific Garbage Patch

An interactive, 3D, touch-friendly science project website.

**Live site:** https://garbage.zaney.us

## Features
- **3D wave field** hero built with Three.js
- **Interactive 3D globe** (D3.js): drag or swipe to spin, and tap a gyre to fly to it and see its 4 major surface currents
- The **5 major ocean gyres** and their currents, plus the location of the **Great Pacific Garbage Patch**
- Flip cards, 3D tilt cards, a swipeable photodegradation timeline, and food-chain bioaccumulation explorer
- **Gyre Cleanup Challenge**: a touch mini-game showing why cleanup is hard (microplastics, bycatch, constant inflow)
- Prevention pledge, a quiz, and a full sources/bibliography section
- Every image and video has a caption and source credit

## Structure
```
public/index.html   # the whole site (single file)
wrangler.jsonc      # Cloudflare Workers static-assets config (custom domain)
```

## Run locally
Open `public/index.html` in a browser, or serve it:
```bash
python3 -m http.server --directory public 8000
```

## Deploy (Cloudflare)
```bash
npx wrangler@4 deploy
```

## Credits
Research sources, image credits (NOAA, USFWS and others via Wikimedia Commons) and video credits are listed in the site's **Sources** section.
