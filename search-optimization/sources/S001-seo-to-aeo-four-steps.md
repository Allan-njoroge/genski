# S001: From SEO to AEO in four steps (video transcript)

- **Type:** YouTube video transcript, about 16 minutes, 10 chapters
- **Author:** the founder of Searchable, an AI-search analytics SaaS, and formerly of the SEO agency Verb Brands (named "Chris Donley" in the auto-generated transcript; the spelling may be wrong)
- **Added:** 2026-12-07
- **Focus:** Getting a business mentioned and cited by AI answer engines: content, measurement, technical setup, and off-site authority

## 1. Source analysis

**What it teaches:** Google isn't dead, but search is shifting to AI answers, including inside Google. AEO and GEO are a layer on top of SEO. Four areas: (1) write citable content (question-led, E-E-A-T, semantic richness, FAQs); (2) track mentions and citations rather than clicks; (3) technical setup (Organization and Article schema, HTML over JavaScript, alt text and transcripts, clear structure, crawler access, sitemaps, llms.txt); (4) build authority off the website (communities, knowledge bases, digital PR).

**Most valuable contributions:**
1. **The core model:** AI engines compose answers from top-ranking and trusted sources, so SEO remains the foundation and AEO is an extra layer.
2. **Question-led, conversational content** instead of keyword-led content, with the dictation tip for natural writing.
3. **Mentions and citations as the success metric**, since clicks undercount AI search.
4. **Off-site authority:** the brand's description across the web shapes AI answers, not only its own site.
5. **Owning objections** on your own pages to shape AI sentiment.

**Limits:** Several statistics are unsourced or loosely stated; parts of the technical section are imprecise; the video promotes the author's product; ethics are mentioned only briefly (don't spam forums).

## 2. Where each concept went

| Concept | File |
|---|---|
| Google still dominant; AI Overviews; AEO as a layer over SEO; platforms use different sources | `SKILL.md` core model |
| Question-led headings, long-tail questions | `references/content.md` §1 |
| Conversational expert voice, dictation tip | `references/content.md` §3 |
| E-E-A-T, expert commentary, quotes and statistics, multiple perspectives | `references/content.md` §4 |
| Addressing limitations and objections | `references/content.md` §5 |
| Semantic richness vs. keyword repetition | `references/content.md` §6 |
| Headings, bullets, lists, tables (features, pricing), FAQs | `references/content.md` §7 |
| Mentions, citations, competitor comparison, prompt tracking | `references/measurement.md` §1–3 |
| Organization schema, sameAs, "social fortress" | `references/structured-data.md` §1 |
| Article schema: real author, details, freshness | `references/structured-data.md` §2 |
| HTML over JavaScript | `references/technical.md` §1 |
| Alt text, video transcripts | `references/technical.md` §2 |
| Logical structure, no single-page sites, don't hide valuable content | `references/technical.md` §3 |
| Don't block crawlers; robots.txt | `references/technical.md` §4 |
| Sitemaps to Google and Bing | `references/technical.md` §5 |
| llms.txt | `references/technical.md` §6, `TENSIONS.md` T3 |
| UGC (Reddit, Quora), honest replies, no fake accounts | `references/off-site-authority.md` §1 |
| Knowledge bases (Wikipedia, Crunchbase, Yelp, Maps), entity strength | `references/off-site-authority.md` §2 |
| Digital PR, original data reports, journalists, differentiated opinion | `references/off-site-authority.md` §3 |

## 3. Filtering report: what was removed and why

| Removed | Reason |
|---|---|
| Searchable product pitch (prompt tracking, analytics, "co-pilot" agent), links in description | Promotion. The tracking method was kept in tool-neutral form |
| Subscribe request and channel statistics ("82% haven't subscribed") | Promotion |
| Author credentials (20 years in SEO, 100-person agency, Bugatti and Aston Martin) | Credentials, not technique |
| "90% of founders and marketers said AEO was the biggest revenue opportunity in 2026" | Unsourced survey claim used as a hook |
| "It was so easy to gain traffic in 2009 and now that opportunity exists again" | Motivational framing, no technique |
| Teaser for a video on ChatGPT ads | Promotion, off topic |
| Named tools (Wispr Flow, Loom) | Kept as "voice-to-text tool or screen recording" so the tip doesn't date |

## 4. Critical notes on the source

- **Unverified statistics.** "13–14 billion Google searches a day" (attributed to SparkToro), "more than 50% of searches end with AI Overviews", "7 billion AI Overviews a day", and "answers increased by up to 30% for ChatGPT and Perplexity". None are cited precisely. The 30% figure may loosely echo published GEO research (which reported visibility gains from adding citations, quotes, and statistics), but that can't be confirmed from the transcript. Not repeated as facts except where clearly labelled as the source's claim.
- **"Bing is what powers ChatGPT"** is an overstatement. Bing has been a search partner for ChatGPT's web search, but ChatGPT also runs its own crawlers and other sources. Softened in technical.md §5.
- **robots.txt and sitemaps are conflated.** The source says you "submit site maps" by updating robots.txt. robots.txt controls crawler access and can reference a sitemap; submission happens in Google Search Console and Bing Webmaster Tools. Corrected.
- **Training data vs. retrieval are conflated.** The source calls Yelp and Google Maps "primary training data". Some of their influence comes from training, some from live retrieval and grounding. The practical advice (be accurately listed) holds either way; the wording was generalised.
- **Wikipedia advice needs a guardrail.** "Get your business listed on Wikipedia" ignores Wikipedia's notability and conflict-of-interest rules. Guardrail added in off-site-authority.md §2.
- **Freshness can be gamed.** "Keep it fresh, update the schema" could be read as changing dates without changing content. Clarified that dates change only with real updates.
- **FAQ markup.** The source praises FAQs as content. Google has since limited FAQ rich results to a narrow set of sites; noted in structured-data.md §3.
- **Repetition in the transcript.** "Three quick wins for article schema" is announced twice and the second list is actually technical tips. Reorganised.
- **Transcription errors** ("chat GBT", "EAT", "aentic", "robot.ext", "LLM.ext", "Crunchb", "SMMES", "site" for "cite") normalised.

## 5. Verdict

Good foundation. It gives a clear, practical model for AI search (SEO as the base, AEO as a layer) and a complete four-part structure that now organises the skill. Its statistics are weak and some technical details are loose, so they were corrected or flagged. It is light on traditional SEO fundamentals (keyword research, internal linking, page speed, local SEO), which are listed as gaps in `TENSIONS.md`.
