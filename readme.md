# anirban.work

Source for [anirban.work](https://anirban.work) — a personal portfolio site for Anirban Bhattacharya, a freelance software developer and backend/cloud engineer.

## What's here

- **`index.html`** — the entire site: hero, experience, skills/stack, projects, and contact sections, plus an embedded "Ask Anirban" AI chat widget (backed by an Amazon Bedrock RAG API) that lets visitors ask questions and get answers grounded in the site's content.
- **`404.html`** — custom not-found page.
- **`favicon.svg`** — site favicon.
- **`robots.txt`** / **`sitemap.xml`** — search engine crawling and indexing config.
- **`firebase.json`** / **`.firebaserc`** — Firebase Hosting configuration (serves the static site with an SPA-style rewrite so all routes fall back to `index.html`).
- **`CNAME`** — custom domain mapping (`anirban.work`).

## Stack

Plain HTML, CSS, and vanilla JavaScript — no build step, no framework, no dependencies. Structured data (JSON-LD) is embedded for SEO.

## Running locally

Since there's no build process, just serve the directory with any static file server, e.g.:

```bash
npx serve .
```

Then open the printed local URL in a browser.

## Deployment

The site deploys to Firebase Hosting:

```bash
firebase deploy
```

This publishes the contents of the project root (per `firebase.json`) to the `suman-graphics` Firebase project, served at the custom domain configured in `CNAME`.
