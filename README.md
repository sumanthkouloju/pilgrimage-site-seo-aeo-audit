# SEO, AEO & GEO Audit: Pilgrimage-Tour Booking Website (Case Study)

**When:** August 2026 · **Where:** in-house, while I was SEO Specialist at a non-profit temple organisation in Hyderabad
**Site:** a WordPress website that sells guided pilgrimage tours (yatras) in India and abroad
**My role:** I ran the audit with an AI-assisted workflow (Claude for analysis and drafting), reviewed the findings, set the priorities and handed each fix to the right owner.

> The site and organisation are anonymised. No client data, staff details or security specifics are included.

---

## The goal
Find what was stopping the tour pages from ranking and converting, and get them ready for AI search (Google AI Overviews, ChatGPT Search, Perplexity), in a plan a small team could finish in about four weeks.

## What I checked
- **Technical:** HTTPS, mobile rendering, sitemap and robots.txt, Core Web Vitals (PageSpeed Insights)
- **On-page:** titles, meta descriptions, one clear H1 per page, internal links
- **Content integrity and trust:** homepage content, legal pages, contact details, reviews
- **Structured data:** what schema existed vs what the tour pages needed
- **AI-search readiness (AEO/GEO):** whether pages give direct, quotable answers with clear facts (price, duration, season, who leads the tour)

## Key findings
| Priority | Finding | Why it mattered |
|---|---|---|
| Critical | Unrelated content had been inserted on the homepage | Trust and spam-signal risk; escalated to the web admin for a security clean-up |
| High | A homepage tour card linked to the wrong tour page | Visitors interested in one tour landed on another |
| High | Legal pages named a different city for disputes than the business address | Consistency and trust; sent to the manager for legal review |
| High | No structured data on any tour page | No rich results, and AI engines had to guess price, duration and route |
| Medium | Some sub-pages had missing or thin meta descriptions and unclear H1s | Lower click-through from search |
| Medium | Long paragraphs instead of definitions, lists and comparison tables | Hard for featured snippets and AI answers to extract |
| Medium | Tour pages didn't link to related tours; blog posts didn't link to tours | Authority and cross-sell lost |

**Strengths I recommended keeping:** detailed tour pages with itinerary, cost and FAQs; HTTPS; mobile-friendly layout; visible reviews; downloadable calendars in English and Telugu.

## What I recommended

### 1. Structured data (schema)
JSON-LD for each flagship tour, plus Organization / LocalBusiness and BreadcrumbList, validated in Google's Rich Results Test. Pattern used (values illustrative):

```json
{
  "@context": "https://schema.org",
  "@type": "TouristTrip",
  "name": "Char Dham Yatra by Helicopter",
  "description": "6-day pilgrimage to Yamunotri, Gangotri, Kedarnath and Badrinath",
  "touristType": "Pilgrims",
  "itinerary": { "@type": "ItemList", "numberOfItems": 4 },
  "offers": { "@type": "Offer", "priceCurrency": "INR", "price": "…", "availability": "https://schema.org/InStock" }
}
```
Plus **FAQPage** markup for the questions pilgrims actually ask ("best time to visit Kedarnath", "what is included", "how to handle altitude").

### 2. AEO: answer-first content
- A short definition block at the top of each tour page ("What is Char Dham?" followed by the four temples and altitudes as a list).
- Comparison tables (helicopter vs road: days, physical effort, cost).
- Step-by-step guides ("How to prepare for the yatra": medical check, packing, arrival).

### 3. GEO: make facts easy for AI engines to quote
- One clear sentence per tour with route, duration, season, price and who organises it.
- Named guides or organisers with a short bio (E-E-A-T).
- Reviews with ratings in structured form; explicit booking season dates.

### 4. Internal linking
"Related yatras" blocks (e.g. Char Dham → shorter Do Dham / Ek Dham variants; Nepal → Kailash Mansarovar), and blog posts linking back to the matching tour.

### 5. Hygiene
Bulk-fix meta descriptions and H1s, check sitemap coverage, re-test Core Web Vitals, then resubmit the sitemap and monitor Search Console and GA4.

## Roadmap I handed over
| Week | Work | Owner |
|---|---|---|
| 1 | Security clean-up, broken link, legal-page fix | Web admin, manager, content |
| 2 | Tour schema + FAQ schema, meta descriptions, H1s | SEO (me), content |
| 3–4 | Definition blocks, comparison tables, guide markup, internal links, speed check | SEO (me), content, admin |
| Ongoing | Monthly Search Console check, quarterly content refresh, AI-answer citation checks | SEO |

## What this shows
- Running a structured technical + on-page + AI-search audit on a live site
- Turning findings into owner-assigned, time-boxed tasks for a non-technical team
- Practical schema, AEO and GEO work for a niche travel/pilgrimage vertical
- Using AI tools to speed up analysis while keeping judgement and prioritisation human

*No ranking, traffic or AI-citation outcome is claimed here; results depend on implementation.*
