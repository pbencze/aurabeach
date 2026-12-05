# metagoods

A minimal React app that displays the metagoods name.

## Local development

Requires Node.js 20.19+ or 22.12+.

```sh
npm install
npm run dev
```

Create a production build with `npm run build`. To test the built site locally, run `npm run preview`.

## Deploy to Cloudflare Workers

Authenticate with Wrangler, then build and deploy the static assets:

```sh
npm install
npx wrangler login
npm run deploy
```

Wrangler publishes the `dist` directory as static assets for the `metagoods` Worker. To use `www.metagoods.com`, add it as a custom domain in the Worker settings and make sure its DNS is managed by Cloudflare. The existing `CNAME` file records the domain previously used for GitHub Pages; Cloudflare uses the Worker custom-domain setting instead.
