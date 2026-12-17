# Convex backend

The Convex functions behind the contact and activation forms. They are not part
of the deco site build: the site only calls them through `convex/browser`
(mapped in the root `deno.json`) using `CONVEX_HTTP_URL`.

They live in this folder, with their own `package.json`, because a root
`package.json` makes the Cloudflare Worker builder treat the repo as a non-Deno
project.

```sh
cd convex-backend
npm install
npx convex dev          # or: npx convex deploy
```

Keep your local `.env.local` (`CONVEX_DEPLOYMENT`) in this folder.
