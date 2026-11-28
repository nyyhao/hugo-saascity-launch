# Hugo SaaSCity Launch Theme

A minimalist, zero-JavaScript [Hugo](https://gohugo.io/) theme designed for SaaS product launch pages, developer tools, and versioned release changelogs.

![SaaSCity Launch Theme Preview](https://raw.githubusercontent.com/nyyhao/hugo-saascity-launch/main/images/screenshot.png)

## Features

- **Zero JavaScript:** Pure HTML and CSS (~3 KB) for instant load times and 100 Lighthouse performance.
- **Technical SEO & Schema Built-In:** Emits `<link rel="canonical">`, Open Graph / Twitter metadata, and `SoftwareApplication` JSON-LD from `hugo.toml`.
- **AI-Crawler-Ready `robots.txt`:** Ships a clean `layouts/robots.txt` template declaring search and AI answer crawlers plus your `sitemap.xml`.
- **Versioned Changelog:** Dedicated `content/changelog/` section with dated version tags and homepage preview cards.

## Installation

Add as a Hugo Module in `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/nyyhao/hugo-saascity-launch"
```

Or clone into `themes/hugo-saascity-launch`:

```bash
git clone https://github.com/nyyhao/hugo-saascity-launch.git themes/hugo-saascity-launch
```

See [`exampleSite/hugo.toml`](https://github.com/nyyhao/hugo-saascity-launch/blob/main/exampleSite/hugo.toml) for a complete configuration example.

## License

MIT — maintained by [SaaSCity](https://saascity.io).
