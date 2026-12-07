---
name: search-optimization
description: Principles for making a website, its pages, and a brand findable, understood, and cited by both traditional search engines and AI answer engines. Covers SEO, AEO (answer engine optimisation), and GEO (generative engine optimisation) for Google, Google AI Overviews, Bing, ChatGPT, Gemini, Claude, and Perplexity. Covers writing question-led, answer-first content, E-E-A-T and expert signals, semantic richness instead of keyword stuffing, FAQs, lists, and comparison tables, schema markup and JSON-LD (Organization, Article, author), crawlability and server-rendered HTML, robots.txt and AI crawlers, sitemaps, site structure, alt text and transcripts, llms.txt, off-site authority (forums, knowledge bases, listings, digital PR), and measuring AI visibility through mentions and citations. Use this skill whenever writing or restructuring web content, blog posts, landing pages, or FAQs meant to be found; building or reviewing a website's pages, metadata, structured data, robots.txt, or sitemap; planning SEO, AEO, or GEO strategy; or asking why a site or brand doesn't appear in Google or AI answers, even if the task only says "make this rank" or "get us into ChatGPT".
---

# Search Optimization

People now find businesses in two ways: by searching (Google, Bing) and by asking (ChatGPT, Gemini, Claude, Perplexity, and Google's own AI Overviews). This skill covers both. The goal is the same in each case: when someone looks for what you offer, your content is the answer they get, and your brand is named and linked in it.

## The core model

AI answer engines don't replace search; they sit on top of it. When answering a question, most of them retrieve top-ranking search results and trusted sources, then compose one answer from several of them *(Source S001)*. Two things follow:

1. **SEO is the foundation.** A page that can't be crawled, indexed, or trusted won't be retrieved, so it can't be cited. AEO and GEO are an extra layer on top of an existing SEO strategy, not a replacement for it *(Source S001)*.
2. **The unit of success changes.** Search rewards a page that ranks for a keyword. AI answers reward a passage that answers a specific question clearly, from a source the model trusts, so it's easy to lift and cite *(Source S001)*.

| Term | Means | Success looks like |
|---|---|---|
| **SEO** | Search engine optimisation | Ranking and clicks in search results |
| **AEO** | Answer engine optimisation | Being the answer in AI Overviews, chat assistants, voice |
| **GEO** | Generative engine optimisation (often used interchangeably with AEO) | Being mentioned and cited in AI-generated answers |

Each AI platform draws on a different mix of sources, so visibility on one doesn't guarantee visibility on another *(Source S001)*. Track them separately.

## Before you start

- Read the project's `AGENTS.md` first. Use the project's framework, CMS, content conventions, and existing SEO setup (meta tags, schema, sitemap generation). Where the project's conventions differ from this skill, follow the project.
- Identify the task: **content** (writing or restructuring pages), **technical** (code, markup, crawling), **off-site** (authority beyond the website), or **measurement**. Open the matching reference file.
- Ask who is searching and what they would actually type or say. Write down 5–10 real questions before writing or restructuring anything. If the user has customer language (sales calls, support tickets, reviews), use it.

## The four pillars

### 1. Content AI can cite

- **Build around questions, not keywords.** Instead of targeting "CRM software", answer "What is the best CRM for a small business that wants a fast setup?" Use natural question phrasing in H1, H2, and H3 headings *(Source S001)*.
- **Answer first, then expand.** Put a direct, self-contained answer in the first one or two sentences under each question heading, then add detail. A passage should still make sense if quoted alone *(Added)*.
- **Write conversationally, as an expert talking to a friend.** One way to get there is to dictate the answer out loud, then edit the transcript *(Source S001)*.
- **Show experience and expertise (E-E-A-T).** Include first-hand experience, named expert commentary, case studies, testimonials, and statistics and quotes from authoritative sources. Give several perspectives on complex topics *(Source S001)*.
- **Address limitations and objections openly.** If you don't, the AI answer will be shaped by whoever does *(Source S001)*.
- **Use semantic richness, not repetition.** Cover the topic with natural variations, related concepts, and many related questions. Never repeat a keyword to rank *(Source S001)*.
- **Structure for retrieval.** Use clear headings, short sections, bullet points, lists, and tables, especially for feature and pricing comparisons. Add an FAQ section with each question as a heading and a clear answer under it *(Source S001)*.

See `references/content.md`.

### 2. A site machines can read

- **Put important content in the HTML.** Many AI crawlers don't run JavaScript. Content that only appears after client-side rendering may be invisible to them. Use server-side rendering or static generation for content pages *(Source S001; detail Added)*.
- **Describe non-text content.** Give images meaningful alt text and give videos transcripts *(Source S001)*. These also serve accessibility; apply the `frontend-accessibility` skill.
- **Use a clear, logical structure.** Give each topic its own page in a sensible hierarchy. Don't cram everything onto one long page, and don't hide valuable content behind tabs, logins, or interactions *(Source S001)*.
- **Let the right crawlers in.** Check `robots.txt` doesn't block search and AI crawlers you want, and submit an XML sitemap to Google Search Console and Bing Webmaster Tools *(Source S001; detail Added)*.
- **Add structured data.** At minimum, `Organization` schema for the brand (with links to official profiles) and `Article` schema with a real, credentialed author, headline, publish date, last-modified date, and key entities. Keep it accurate when content changes *(Source S001)*.

See `references/technical.md` and `references/structured-data.md`.

### 3. Authority beyond the website

AI models learn about a brand from the whole web, not just its own site *(Source S001)*. Build a consistent, accurate presence in:

- **Communities** such as Reddit, Quora, and niche forums: answer real questions helpfully and disclose that you work for the company.
- **Knowledge bases and listings** such as Wikipedia (only where the subject is genuinely notable, and never edited by the company itself), Crunchbase, Google Business Profile, Yelp, and industry directories.
- **Publications:** earn mentions through digital PR such as original data, expert comment for journalists, and a differentiated point of view.

See `references/off-site-authority.md`.

### 4. Measure what matters

Clicks undercount AI search success because many people get their answer in the chat *(Source S001)*. Track how often the brand is **mentioned** in AI answers, how often the site is **cited** as a source, the **sentiment** of those answers, and how this compares with competitors, across a fixed set of realistic prompts. See `references/measurement.md`.

## Guardrails

- **No manipulation.** No fake accounts, undisclosed promotion, review gating, keyword stuffing, hidden text, cloaking, fake freshness (changing dates without changing content), or invented statistics, experts, or testimonials. These break platform rules and, in many places, consumer-protection law. They also destroy the trust that AI and search systems are trying to measure *(Added)*.
- **Truth over citability.** Don't overstate claims to make them quotable. An AI engine that repeats a false claim about a product damages the brand when users find out *(Added)*.
- **Don't promise rankings or citations.** Search and AI results vary by user, location, wording, and time, and providers change their systems often *(Added)*.
- **Treat numbers as volatile.** Statistics on AI search usage and platform behaviour go out of date quickly. Check current figures before quoting them to the user.

## Reference map

| File | Read it when |
|---|---|
| `references/content.md` | Writing, restructuring, or auditing pages, articles, landing pages, or FAQs for search and AI citation |
| `references/technical.md` | Building or reviewing a site's rendering, crawlability, robots.txt, sitemaps, site structure, media, or llms.txt |
| `references/structured-data.md` | Adding or reviewing schema markup and JSON-LD (Organization, Article, author, FAQ) |
| `references/off-site-authority.md` | Planning community engagement, listings, knowledge bases, or digital PR |
| `references/measurement.md` | Setting up tracking, choosing metrics, or reporting on SEO and AI visibility |

In the reference files, *(Source S00n)* marks material taken from a source and *(Added)* marks editorial interpretation that isn't from a source. Where sources disagree, the tension is logged in `TENSIONS.md`. Don't settle it on your own; use whichever approach fits the context.
