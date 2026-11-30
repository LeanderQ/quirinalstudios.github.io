# Site change log: November 2026

Newest first within each section. Commit codes refer to this repository.
"Was" scores are the audit scores before each change.

## Content and features

| Date | Change | Commit |
|---|---|---|
| Nov 12 | News page, Atom feeds for the studio and each app, launch and release posts | c167cc5, 65b9312 |
| Nov 12-13 | Basic Reader 1.1-1.4 features on its product page and FAQ; corrected search model in launch drafts | fb03d56, f15c5dd, 51656e0 |
| Nov 13 | Basic Reader 1.4 news post | c10db18 |
| Nov 26 | iPip badges and home page formatting | 6f6b8ff to 0f1e677 |
| Nov 29 | $4.99 CAD shown with one-time purchases on both app pages, the FAQ and news posts | 4ff01e2 |
| Nov 29 | Basic Reader page: platform title, price and requirement note, links to paid features and FAQ, purchase help, closing download box, app structured data, smaller icon; removed an iCloud sync claim from a free feature; FAQ platform answer includes iPad and Mac; no OS version numbers | This commit |

## Analytics and privacy

| Date | Change | Commit |
|---|---|---|
| Nov 27 | HeyCatch analytics behind a consent banner, website privacy section, short links `/x` `/t` `/r` `/i` | e298c14 |
| Nov 27 | Privacy wording: apps receive only anonymous crash reports | 6ce047f |
| Nov 27 | Privacy wording: Cloudflare page load measurement | 290dae3 |

## Search audit (geo-audit@v5)

| Finding | Was | Change | Commit |
|---|---|---|---|
| t_canonical | 0.0/3 | Self-referencing canonical address on every public page | 1302ee8 |
| t_https | 0.0/2 | Always Use HTTPS and HSTS (30 days, no subdomains) | Cloudflare setting |
| c_title | 0.9/2 | Unique 30-60 character titles; `seo_title` for news posts | d2be107 |
| a_org_schema | 0.0/2 | Organization markup, logo and social profiles | ab69657 |
| c_meta_description | 0.8/2 | 110-160 character descriptions; empty download buttons hidden | aa681ac |
| t_orphan_pages | 2.0/3 | Breadcrumbs, related links, app news lists, site-wide navigation | 255708b, e2a4c25 |
| c_duplicate_titles | 0.0/1 | Internal links use final-slash addresses | e475ce7 |
| c_image_dimensions | 0.0/1 | Width and height on every image | e475ce7 |
| c_social_cards | 0.0/1 | Share cards and 1200x630 images, including short links | 41317a0 |
| c_hierarchy | 1.7/2 | No skipped heading levels | a097f25 |
| g_structured_data | 0.0/1 | Article markup on news posts and press releases | a097f25 |
| g_structured_data | 0.5/1 | WebPage markup on the other pages | e52ed9b |
| c_question_headings | 0.0/2 | FAQ questions marked as headings; Dice answer rewritten. News and press releases left as they were | e52ed9b |
| t_sitemap_fresh | 0.0/2 | Generated sitemap, IndexNow key and publish workflow | e52ed9b |
| t_robots | 0.0/1 | `robots.txt` with sitemap link | e52ed9b |
| t_security_headers | 0.0/1 | Security headers, content policy in report-only mode (see `security-headers.md`) | Cloudflare rule |

## Product audit (Dice With the Universe)

| Finding | Was | Change | Commit |
|---|---|---|---|
| D1 Positioning | 19/25 | Audience line, new opening text, classic Farkle scoring line | 39dd849 |
| D2 Conversion clarity | 17/25 | iPhone note, links to pricing and the FAQ, smaller icon | 39dd849 |
| D3 Trust | 6/20 | Apple purchase, refund and restore line; visible X, TikTok and Facebook links | 4ff01e2 |
| D5 SEO basics | 10/15 | Farkle in the title, game and FAQ structured data, `llms.txt`, price | 4ff01e2 |

An earlier D1 result for the home page (2/25) was not acted on; the audit was re-run against the Dice page.

## Decided against

- Press release wording and prices stay as published.
- No founder name or photo added to the Dice page; no Reddit link.
- No comparison page, extra image sizes, home page feature lists or `/pricing` page.

## Open items

- Raise the HSTS Max Age to 12 months once it has run without problems (around December 4).
- Enforce the content security policy after checking the browser console (around December 6).
- Confirm in the HeyCatch dashboard that `x` is the letter for X.
- Update the HeyCatch brief: iPhone only, a dice-builder, $4.99 CAD (US store shows $3.99).
- Player quotes, a player count and outside mentions, when real ones exist.
- "Strategy" wording remains in a Dice page heading and the Dice news post.
- Basic Reader's comparison prices for other apps sit beside a CAD price; check their currency.
- Optionally submit the sitemap in Google Search Console.

## When prices or details change

Update the visible text, the structured data on the Dice page and FAQ, and `llms.txt` together.
