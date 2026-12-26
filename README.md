<h1 align="center">BCBS VT RSS</h1>

<p align="center">
  <strong>A full-text RSS feed for the Blue Cross Blue Shield of Vermont Be Well VT blog, published to GitHub Pages</strong>
</p>

<p align="center">
  <code>RSS 2.0</code> &bull;
  <code>GitHub Pages</code> &bull;
  <code>full articles</code>
</p>

---

> **Archived.** I abandoned this idea. It wasn't needed, and it wasn't worth the effort to keep going.

BCBS VT RSS is a small Node.js script that turns the Be Well VT blog into a feed you can follow in a feed reader. It reads every page of the blog archive, fetches each article's title, date, categories, header image and body, and writes them to an RSS 2.0 file that GitHub Actions can publish to GitHub Pages.

## Why this exists

The Be Well VT blog has no RSS feed, so keeping up with its benefits updates, wellness posts and community stories means remembering to check the site. This feed carries the complete article, so you can read it in your feed reader or use it in other RSS tools.

## Quick start

You need Node.js 20.11 or newer.

```bash
npm install
npm run generate
```

The script writes the feed to `site/feed.rss`. Serve `site/` locally to check it, and run the tests with `npm test`.

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `RSS_OUTPUT_PATH` | `site/feed.rss` | Custom output path for the generated file |
| `RSS_CONCURRENCY` | `5` | Number of concurrent fetches while crawling |
| `RSS_TIMEOUT_MS` | `15000` | Request timeout in milliseconds |
| `FEED_TOKEN` | none | Private folder name under `site/` for the feed, so only people with the full URL can find it |
| `FEED_URL` | none | Public URL for the feed (adds the Atom self-link) |
| `SITE_URL` | none | Public base URL (adds channel artwork from `site/feed-logo.jpg`) |

```bash
FEED_URL="https://example.github.io/bcbs-rss/feed.rss" npm run generate
```

## Publishing

The workflow in `.github/workflows/refresh-feed.yml` runs the tests, generates the feed and publishes `site/` to GitHub Pages. It's set to run on pushes to `main`, on manual runs and on a weekly schedule. It reads `FEED_TOKEN` from a repository secret and publishes the feed under that private path, so you need the full URL to subscribe.

---

<p align="center">
  <sub>
    Built by <a href="https://ames.consulting">Oliver Ames</a> in Vermont
    &bull; <a href="https://github.com/oliverames">GitHub</a>
  </sub>
</p>
