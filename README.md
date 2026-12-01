# Ricardo Lousada

Personal site built with Next.js. The home page is a profile. `/blog` lists posts, and `/blog/manage` is where posts are written. A chat panel on the site talks to a model through OpenRouter.

## Run it locally

From this folder:

```powershell
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). If that port is already taken, Next.js prints the port it used (often `3001`).

`npm run build` then `npm start` runs the production build on your machine.

## Environment variables

Copy nothing into Git. Put secrets in `.env` in this folder. `.gitignore` already excludes that file.

| Name | Used for |
| --- | --- |
| `OPENROUTER_API_KEY` | The chat panel. The key stays on the server. |
| `BLOG_WRITE_KEY` | Creating, editing, and deleting blog posts. |
| `NEXT_PUBLIC_SITE_URL` | Public site address sent with chat requests. Locally this can be `http://localhost:3001`. |

Restart `npm run dev` after you change `.env`. Next.js only reads that file when the server starts.

## Write a blog post

1. Set `BLOG_WRITE_KEY` in `.env` to a long random string.
2. Start the site from this folder.
3. Open `/blog/manage`.
4. Paste the same string into the write-key field, then publish.

The live site does not see `.env`. On Vercel, add `BLOG_WRITE_KEY` under **Settings → Environment Variables**, then redeploy. Until that deployment is Ready, saving a post returns “Writing is not configured.”

## Deploy

The longer deploy steps are in `vercel.md`. In short: push this folder to GitHub without `.env`, import the repo in Vercel, set the three variables there, and redeploy after any variable change.
