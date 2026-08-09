# defencecorehq.github.io

Single-page landing site for **Defencecore** — security monitoring for Supabase
applications. Static, no build step, no dependencies.

Live at **https://defencecorehq.github.io/**

---

## SEO posture: this page is a companion, not a competitor

`index.html` sets:

```html
<link rel="canonical" href="https://defencecore.com/">
```

**Option A (mirror/companion) was chosen deliberately.** This is a full product
landing page — hero, detections, pricing, FAQ — which makes it the same page
type and the same commercial intent as the defencecore.com homepage. Any query
it could win sits directly adjacent to the main site's existing set (supabase
row level security, supabase auth monitoring, supabase analytics, supabase api
security), so a self-referencing canonical would put two near-identical
commercial pages into the same result set and split the signal between them.

GitHub Pages cannot serve 301 redirects, so `rel=canonical` is the correct
consolidation tool here: the page stays crawlable, useful and shareable, and any
ranking signal it earns passes to https://defencecore.com/.

**Expected behaviour: this page does not rank on its own.** That is the point.
If it ever needs to rank independently, it must first be rewritten to answer
genuinely different queries than the main site — not just re-canonicalised.

Consistent with that choice:

- `robots.txt` allows full crawling. A blocked page cannot be crawled, and an
  uncrawled page's canonical is never read. **Do not add `Disallow: /`.**
- `sitemap.xml` lists the URL so crawlers discover it and read the canonical.
  Listing a canonicalised-away URL is intentional, not an oversight.

---

## Deploy (GitHub Pages)

This repo is an organisation Pages repo (`<org>.github.io`), so it publishes at
the domain root.

1. Push to `main`:
   ```bash
   git add .
   git commit -m "Supabase security monitoring landing page"
   git push origin main
   ```
2. On GitHub: **Settings → Pages**
3. **Source:** `Deploy from a branch`
4. **Branch:** `main` · **Folder:** `/ (root)` → **Save**
5. Wait for the green check on the *pages-build-deployment* action, then load
   https://defencecorehq.github.io/

No `CNAME` file is included, because no custom domain was specified. To add one
later: create a file named `CNAME` containing only the hostname (e.g.
`go.defencecore.com`), point a DNS `CNAME` record at `defencecorehq.github.io`,
then update the absolute URLs in `index.html` (`og:image`, `twitter:image`,
JSON-LD `@id`s), `robots.txt` and `sitemap.xml`. Leave the `rel=canonical`
pointing at https://defencecore.com/.

### After deploying

- Validate the structured data:
  https://search.google.com/test/rich-results
- Re-check the social card once the OG image URL is live:
  https://cards-dev.twitter.com/validator

---

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The entire page. Inlined CSS, inline SVG, zero JavaScript. |
| `og.png` | 1200×630 social card referenced by the Open Graph and Twitter tags. |
| `robots.txt` | Allows crawling, points at the sitemap. |
| `sitemap.xml` | Single URL entry. Update `<lastmod>` on meaningful edits. |
| `.nojekyll` | Skips Jekyll processing so files publish exactly as committed. |

The previous phone-number-fraud page that lived at `index.html` is preserved in
git history and can be recovered with:

```bash
git show 8989998:index.html > phone-reputation-check.html
```

---

## Performance and accessibility constraints

Keep these true when editing:

- **Zero external requests.** No CDN, no web fonts, no analytics, no embeds.
  All CSS is inlined in one `<style>` block; the favicon is a `data:` URI SVG;
  icons are inline SVG. System font stack only.
- **Zero JavaScript.** The page renders completely with JS disabled. If JS is
  ever added it must be `defer`red and non-essential to rendering.
- **No layout shift.** Every `<svg>` carries explicit `width` and `height`.
- **No horizontal scroll at 320px.** The log-evidence block scrolls inside its
  own `overflow-x: auto` container rather than widening the page.
- `prefers-reduced-motion: reduce` disables smooth scrolling and transitions.

## Content rules

The copy deliberately contains **no** testimonials, customer logos, user counts,
funding claims, or certifications (no SOC 2, ISO 27001, or GDPR certification is
held, and none is implied). The product is described as **detecting and
explaining** problems — never as blocking or preventing attacks. Keep it that
way; these are accuracy constraints, not stylistic ones.

The metrics in the incident example (`412 failed sign-ins`, `380 distinct
emails`, `4,120 rows`) are labelled illustrative in the page itself. If they are
ever presented as real product output, the caption must change with them.

### Known follow-up

The footer and CTA link to `https://defencecore.com/blog` as the entry point for
the guides. If the main site has dedicated guide URLs (e.g. an RLS guide, an
auth-monitoring guide), swap those in with descriptive anchor text — deep links
beat a blog index, and the anchors are already written to accept them.
