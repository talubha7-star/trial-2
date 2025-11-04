# Modern Site (Next.js + Tailwind)

A clean, responsive starter ready for one-click deploy to Vercel or Netlify.

## Quick Start
1. Install Node.js (v18+).
2. Install dependencies: `npm install`
3. Run locally: `npm run dev`
4. Deploy on Vercel: Import the GitHub repo → Deploy.

## Troubleshooting Deploy (Vercel)
- **Invalid `experimental.appDir`**: Removed. No extra config needed.
- **Error: Couldn't find any `pages` or `app` directory**: Ensure your **repo root** contains these items directly:
  ```
  app/
  package.json
  tsconfig.json
  tailwind.config.ts
  next.config.ts
  postcss.config.js
  ```
  If GitHub shows extra nesting (e.g., `my-website/modern-site-fixed/app`), set Vercel **Project → Settings → Root Directory** to the inner folder or re-upload so the repo root is correct.
