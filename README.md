# AioCast

[AioCast](https://aiocast.com) is a tool for solo podcasters who do not have an editor. Paste one episode's show notes or transcript and get a publish-ready SEO pack you can edit and put on your own site.

**Live site:** https://aiocast.com

## What it does

Paste show notes or a transcript on [aiocast.com](https://aiocast.com). English works best; non-English notes are translated to English in the pack. On the [SEO growth pack](https://aiocast.com/tools/seo-growth-pack) you can also upload a short clip, up to 5 minutes and 10 MB. The result is a draft pack, not a page published for you:

- Title and meta description
- Structured show notes
- SEO article draft
- FAQ blocks when the source supports them
- Schema you can copy (BlogPosting, PodcastEpisode, and FAQ JSON-LD)
- Social scripts
- Markdown and HTML download, a publish checklist, a 7-day publish schedule, and SRT when the transcript is long enough to segment

Edit the draft, then publish it on your own domain. Outputs are drafts. Rankings are not guaranteed.

A filled example is at https://aiocast.com/examples/sample-growth-pack. The same site also has a [title generator](https://aiocast.com/tools/free-podcast-title-generator), a [show notes to HTML](https://aiocast.com/tools/show-notes-to-html) converter, and a [pre-publish SEO checklist](https://aiocast.com/resources/podcast-to-blog-seo-checklist).

It is free to try, with no account required for the daily limit: 3 packs per day per IP and 3 per month per email. Free keeps the last 5 saved packs, and schema copy is included. [Pro](https://aiocast.com/pro-toolkit) is optional when you want unlimited generations and full pack history. Current Pro prices are $12/month (first month $1.90, then $12/month) or $99/year. Confirm the latest plan on that page.

## This repository

This is the Next.js app that serves https://aiocast.com. Production runs on Cloudflare Workers through OpenNext.

### Local development

```bash
npm install
cp .env.example .env.local
npm run dev
```

The dev server listens on http://127.0.0.1:3000.

`.env.example` lists variable names only. Keep real keys in `.env.local` (gitignored) or in the Cloudflare dashboard. Do not commit API keys. If `OPENAI_ENABLED` is not `true`, pack generation uses the local template fallback so the UI can run without a model key.

`npm run lint` and `npm run build` are the local checks. `npm run deploy` builds with OpenNext and deploys the Worker. Plain-text runtime vars live in `wrangler.jsonc`; secrets stay out of git.

## Author

Built by Eric, an independent developer. Questions: [hello@aiocast.com](mailto:hello@aiocast.com).
