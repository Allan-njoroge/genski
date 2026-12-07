# Structured data (schema markup)

Schema markup is structured data, invisible to readers, that tells search engines and AI systems exactly what a page contains and who is behind it *(Source S001)*. Use [schema.org](https://schema.org) vocabulary in JSON-LD format, in a `<script type="application/ld+json">` tag in the server-rendered HTML *(Added)*.

## Contents

1. Organization schema: who you are
2. Article schema: what this page is
3. FAQ markup
4. Rules for all structured data

---

## 1. Organization schema *(Source S001)*

**What:** Foundational markup describing the brand: name, website, logo, description, and links to its official profiles elsewhere.

**Why:** The source calls this how AI "sees you": the entity it knows you as. Clear, consistent organisation data, connected to active social profiles, builds what the source calls a "social fortress" around the entity, so AI understands what the business is.

**How to apply:**
- Put it on the home page (and optionally an About page).
- List every official profile in `sameAs`. Keep those profiles active and consistent with the site's description.
- Use the same name, description, and logo everywhere *(Added)*.

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Ltd",
  "url": "https://example.com",
  "logo": "https://example.com/logo.png",
  "description": "Example makes simple CRM software for small businesses.",
  "sameAs": [
    "https://www.linkedin.com/company/example",
    "https://x.com/example",
    "https://www.crunchbase.com/organization/example"
  ]
}
```

## 2. Article schema *(Source S001)*

**What:** Markup that labels each article: headline, author, dates, and what it's about.

**Three quick wins from the source:**
1. **Attach a real expert as the author,** not a generic admin or the company. Give the author credentials and a bio page. "AI trusts people, not anonymous brands."
2. **Mark up the details, not just the page:** headline, publish date, last-updated date, author, and the key entities the article mentions.
3. **Keep it fresh:** when you update the article, update `dateModified`. AI systems favour content that's maintained and current. Only change the date when the content actually changes *(Added)*.

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "What is the best CRM for small businesses that need leads fast?",
  "datePublished": "2026-03-02",
  "dateModified": "2026-11-18",
  "author": {
    "@type": "Person",
    "name": "Jane Doe",
    "jobTitle": "Head of Sales Operations",
    "url": "https://example.com/authors/jane-doe",
    "sameAs": ["https://www.linkedin.com/in/janedoe"]
  },
  "publisher": { "@type": "Organization", "name": "Example Ltd", "url": "https://example.com" },
  "about": { "@type": "Thing", "name": "Customer relationship management" },
  "mentions": [{ "@type": "SoftwareApplication", "name": "Example CRM" }]
}
```

## 3. FAQ markup *(Added)*

The source stresses FAQ *content* (see `content.md` §7). `FAQPage` schema can describe it, but Google now shows FAQ rich results only for a narrow set of authoritative sites, so don't expect visible rich results from it. The on-page question-and-answer structure matters more than the markup.

## 4. Rules for all structured data *(Added)*

- **Match the visible page.** Markup must describe content the reader can actually see. Marking up things that aren't there is spam under Google's guidelines.
- **Generate it from the same data as the page** (CMS fields, frontmatter) so it can't drift out of sync.
- **Validate it** with Google's Rich Results Test or the Schema.org validator before shipping.
- **Use the most specific type that fits**, for example `Product`, `SoftwareApplication`, `LocalBusiness`, `HowTo`, or `Event`, in addition to the two core types above.
