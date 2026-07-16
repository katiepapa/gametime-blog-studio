# GameTime Blog Studio

A small tool that generates GameTime-voiced, SEO/AI-search-optimized blog
posts from a topic, target audience, and up to 5 product/resource links.

## How it's built

- `index.html` — the frontend. Static HTML/CSS/JS, no build step.
- `api/generate.js` — a serverless function that holds your Anthropic API
  key and calls the Anthropic API on the frontend's behalf. The brand
  voice guide (tone, structure, SEO rules, mandatory CTA, competitor
  exclusion, etc.) lives here, not in the browser.

The frontend never talks to Anthropic directly and never sees your API
key — it only calls `/api/generate` on your own domain.

## Deploy on Vercel (recommended, free tier works)

1. Install the Vercel CLI if you don't have it:
   ```
   npm install -g vercel
   ```
2. From inside this folder, run:
   ```
   vercel
   ```
   Follow the prompts (log in / create a project). Say yes to the
   defaults — no framework, no build command needed.
3. Add your Anthropic API key as an environment variable. Either:
   - Run `vercel env add ANTHROPIC_API_KEY` and paste your key when
     prompted (choose Production, and Preview/Development too if you
     want to test locally against real generations), or
   - Go to your project in the Vercel dashboard → **Settings →
     Environment Variables** → add `ANTHROPIC_API_KEY` with your key.
4. Redeploy so the new environment variable takes effect:
   ```
   vercel --prod
   ```
5. Vercel will give you a live URL (e.g. `gametime-blog-studio.vercel.app`).
   You can attach a custom domain under **Settings → Domains** in the
   dashboard.

### Testing locally before you deploy

```
vercel dev
```
This runs the frontend and the `/api/generate` function together on
`localhost`, using the environment variable you set up. You'll need a
`.env` file locally with `ANTHROPIC_API_KEY=sk-ant-...` for this to
work outside of `vercel dev`'s prompt-based setup — never commit that
file to version control.

## Deploying elsewhere

Any host that supports a Node.js serverless/edge function alongside
static files will work (Netlify Functions, Cloudflare Pages Functions,
AWS Lambda + API Gateway, a small Express server, etc.). The only
requirement is:
- Serve `index.html` as a static file.
- Expose an HTTP endpoint at `/api/generate` that accepts a POST body
  of `{ topic, audience, links }` and returns
  `{ title, metaDescription, body }` (see `api/generate.js` for the
  exact logic to port over).
- Keep `ANTHROPIC_API_KEY` as a server-side secret, never in
  client-side code.

## Notes

- The API key must never appear in `index.html` or any file shipped to
  the browser. It should only ever exist as an environment variable on
  your hosting provider.
- Anthropic API usage is billed per request based on your account's
  pricing. Monitor usage in the Anthropic Console if this app is
  public-facing, since anyone with the URL can generate posts (there's
  no login/rate limiting built in — see below if you want to add
  either).
- Optional hardening you may want to add before sharing this widely:
  a simple password/shared-secret check in `api/generate.js`, and/or
  basic rate limiting per IP, so the endpoint can't be abused by
  strangers who find the URL.
