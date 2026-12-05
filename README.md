# aurabeach

A minimal React app that displays the aurabeach name.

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

Wrangler publishes the `dist` directory as static assets for the `aurabeach` Worker. To use `www.aurabeach.com`, add it as a custom domain in the Worker settings and make sure its DNS is managed by Cloudflare. The existing `CNAME` file records the domain previously used for GitHub Pages; Cloudflare uses the Worker custom-domain setting instead.

To deploy automatically on pushes to `main`, add the `CLOUDFLARE_API_TOKEN` (with permission to deploy Workers) and `CLOUDFLARE_ACCOUNT_ID` repository Actions secrets. The workflow also supports manual runs from the Actions tab on `main`.
