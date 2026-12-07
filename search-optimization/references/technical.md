# Technical setup for search and AI crawlers

How to make sure search engines and AI systems can reach, read, and understand a site. For schema markup, see `structured-data.md`.

## Contents

1. Content in HTML, not only JavaScript
2. Images and video
3. Site structure and hierarchy
4. robots.txt and AI crawlers
5. Sitemaps and webmaster tools
6. llms.txt
7. Technical checklist

---

## 1. Content in HTML *(Source S001; detail Added)*

**What:** The content you want cited must be present in the HTML the server returns, not only injected later by client-side JavaScript.

**Why:** The source says AI systems "mostly read raw HTML". Googlebot renders JavaScript, but many AI crawlers fetch the raw HTML and don't execute scripts *(Added)*. Content rendered only in the browser can be invisible to them.

**How to apply:**
- Use server-side rendering, static site generation, or pre-rendering for content pages. In frameworks such as Next.js, Nuxt, SvelteKit, Astro, and Remix, make sure content pages aren't purely client-rendered.
- Check: fetch the page with JavaScript off (`curl -s <url>` or view source) and confirm the main text, headings, links, and structured data are in the response.
- Use real `<a href>` links for navigation, not click handlers, so crawlers can follow them.
- Put a unique, descriptive `<title>` and meta description on every page, and set canonical URLs to avoid duplicates *(Added)*.

## 2. Images and video *(Source S001)*

**What:** AI crawlers are poor at understanding images and video, so describe them in text.

**How to apply:**
- Write meaningful `alt` text describing what the image shows and why it matters. Decorative images get empty `alt=""`.
- Publish a transcript for every video on the same page, as HTML text.
- Never put important text (pricing, comparison tables, key claims) only inside an image.

This overlaps with accessibility: apply the `frontend-accessibility` skill.

## 3. Site structure and hierarchy *(Source S001)*

**What:** A logical, human-readable hierarchy of pages helps crawlers understand what the business does and what matters most.

**Why:** The source notes that single-page designs, which put all content on one scrolling page, make it hard for AI to tell what the site is about and what's most important.

**How to apply:**
- One main topic per page, with its own URL. Group pages into sensible sections (for example `/products/`, `/guides/`, `/pricing`).
- Use readable URLs and breadcrumb navigation *(Added)*.
- Link related pages to each other with descriptive link text *(Added)*.
- Keep valuable content reachable within a few clicks of the home page. Don't hide it behind logins, tabs that load content on click, infinite scroll, or search-only access.

## 4. robots.txt and AI crawlers *(Source S001; detail Added)*

**What:** `robots.txt` tells crawlers what they may fetch. Make sure it doesn't block the search and AI crawlers you want.

**How to apply:**
- Check for accidental blocks such as `Disallow: /` left over from a staging site.
- Decide deliberately which crawlers to allow. Providers often run separate crawlers for **search and answering** (fetching pages to cite) and for **model training**. Blocking a training crawler doesn't have to block the search one *(Added)*.
- Commonly seen user agents include `Googlebot`, `Bingbot`, `OAI-SearchBot` and `GPTBot` (OpenAI), `PerplexityBot`, `ClaudeBot` and `Claude-SearchBot` (Anthropic), and the `Google-Extended` token (controls Gemini use of content, not Google Search) *(Added)*. Names and purposes change; check each provider's current documentation before relying on them.
- Also check firewall, CDN, and bot-protection settings: they can block AI crawlers even when `robots.txt` allows them *(Added)*.

**Example** (allow everything, point to the sitemap):

```
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

## 5. Sitemaps and webmaster tools *(Source S001; detail Added)*

**What:** Submit an XML sitemap to both Google and Bing.

**Why:** Google is still the dominant search engine and runs AI Overviews. Bing's index is used by several AI assistants; the source says Bing "powers ChatGPT", which is an overstatement (see S001 notes), but Bing visibility does matter for AI search.

**How to apply:**
- Generate `sitemap.xml` automatically from the site's routes, listing only canonical, indexable pages, with accurate `lastmod` dates.
- Submit it in Google Search Console and Bing Webmaster Tools, and reference it in `robots.txt`.
- Note: `robots.txt` controls access; it doesn't submit a sitemap. The source mixes these up.

## 6. llms.txt *(Source S001; see TENSIONS.md T3)*

**What:** A proposed plain-text or Markdown file at `/llms.txt` that summarises a site and links to its key content for language models.

**Status:** Contested. It's a proposal, and major AI providers haven't confirmed that they use it *(Added)*. The source's view is that extra context for crawlers can't hurt.

**How to apply:** Optional and low priority. Add it only after the fundamentals above are in place, keep it accurate, and never put content in it that contradicts the site.

## 7. Technical checklist

- [ ] Main content, headings, links, and JSON-LD are present in the server-rendered HTML.
- [ ] Unique `<title>`, meta description, and canonical URL on every page.
- [ ] Meaningful alt text on images; transcripts for videos.
- [ ] Logical page hierarchy, one topic per page, descriptive internal links.
- [ ] Valuable content isn't hidden behind logins, click-to-load, or infinite scroll.
- [ ] `robots.txt` allows the search and AI crawlers you want; CDN and bot protection don't block them.
- [ ] XML sitemap generated, referenced in `robots.txt`, and submitted to Google and Bing.
- [ ] Structured data in place (see `structured-data.md`).
