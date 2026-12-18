# Plan: Service + Town Pages (e.g. "Battery Replacement in St. Albert")

Status: plan only, nothing built yet. Written 2026-12-18.

## Goal
Rank for searches that name a service and a town, such as "battery boost St. Albert" or
"tow truck Sherwood Park". Right now each town has one general towing page and each service page
is written for Edmonton, so nothing on the site matches these searches directly.

## The main risk: thin "doorway" pages
Google's spam policies name doorway pages: many near-identical pages that swap a city name.
7 services × 7 towns = 49 pages built from one template would look exactly like that, and it
can pull down the whole site. So:
- Build a small first batch, not the full grid.
- Every page needs content that is true for that town only (see "Content per page").
- Skip any combination we can't write something real about.

## Which pages to build first (Phase 1: 12 pages)
It's December, so winter services lead. Towns are the four largest after Edmonton.

| Service | St. Albert | Sherwood Park | Spruce Grove | Leduc |
|---|---|---|---|---|
| Emergency Towing | ✓ | ✓ | ✓ | ✓ |
| Battery Replacement / boost | ✓ | ✓ | ✓ | ✓ |
| Car Winching | ✓ | ✓ | ✓ | ✓ |

Phase 2, after Phase 1 is indexed and shows impressions in Search Console (about 6–8 weeks):
- Roadside Assistance and Tire Replacement in the same four towns.
- The same services in Fort Saskatchewan, Beaumont and Stony Plain.

Probably never: Parking Enforcement per town (it's sold to property managers, not searched by town),
Luxury Car Towing outside Edmonton (low search volume), and Edmonton combos (the service pages
already target Edmonton).

Website traffic data couldn't be checked: the Webflow plan has no Analyze access. Before building,
check Search Console for the town and service searches that already show impressions; that is
better evidence than this table.

## How to build it in Webflow
1. **New CMS collection "Service Areas"** with:
   - `name`, `slug` — slug pattern `{service}-{town}`, e.g. `battery-replacement-st-albert`
   - `service` — Reference to Services
   - `location` — Reference to Locations
   - `h1` — e.g. "Battery Replacement in St. Albert"
   - `meta-description` — under 160 characters
   - `intro` — rich text, the local part of the page (below)
   - `local-faq` — rich text
   - `image` + alt text — a real job photo from that town if possible
2. **URL:** Webflow serves CMS items at `/{collection-slug}/{item-slug}` and can't nest them under
   `/services/` or `/location/`. Proposed collection slug `service-areas`, giving
   `/service-areas/battery-replacement-st-albert`.
3. **Template page** (needs work in the Webflow Designer): hero with the H1, phone and CTA; the local
   intro; the service description pulled from the referenced Service (shared text, kept short);
   local FAQ; links to the town page and the service page; contact block.
4. **Internal links:**
   - Each Location page gets a "Services in {Town}" list (collection list filtered by location).
   - Each Service page gets a "{Service} near Edmonton" list of its towns.
   - Each combo page links to its town page and its service page.
5. **Schema:** in the template's custom code, a `Service` JSON-LD block with `serviceType` from the
   service, `areaServed` from the town, and `provider` pointing to the business already on the home page.
6. **Sitemap:** Webflow adds the new items on its own. Publish each batch together.

## Content per page (what makes each one real)
About 300–500 words. At least half has to be specific to that town:
- **Response time to that town.** The site says "15 minutes on average" for Edmonton. Stony Plain
  is about 40 km from the yard on 81 Ave, so don't repeat 15 minutes for every town unless the
  owner confirms it.
- **Where the calls come from:** main roads and trouble spots, e.g. Anthony Henday and Hwy 2 near
  St. Albert, Hwy 16 near Spruce Grove, Hwy 2 / QE2 and the airport near Leduc, Baseline Rd and
  Hwy 21 near Sherwood Park.
- **One real local job** (vehicle, place, what we did), from the owner.
- **2–3 local FAQs**, e.g. "Do you tow from St. Albert to an Edmonton dealership?",
  "Is there an extra charge to come out to Leduc?"
- **Local reviews** that mention the town, if any exist on the Google Business Profile.

The shared service text (what a battery replacement is, and so on) stays short and is pulled from
the Service item, so it isn't copied into 12 pages.

## Owner input needed before writing
1. Real average response time to each of the four towns.
2. Whether outside-Edmonton calls cost extra (travel fee or per-km), so the pages don't contradict
   the cost guide.
3. One real job story per town (a sentence or two is enough), plus photos if possible.
4. Any Google reviews that name these towns.
5. Approval of the URL pattern `/service-areas/{service}-{town}`.

## Steps and order
1. Owner answers the questions above and approves the 12-page list.
2. Create the Service Areas collection and fields (can be done through the API).
3. Build the template page in the Designer (layout, bindings, schema embed).
4. Write the 12 pages and create them as drafts.
5. Owner reviews the drafts.
6. Add the collection lists to the Location and Service templates.
7. Publish the template and all 12 items together, then log it in `SEO-CHANGELOG.md`.
8. After 6–8 weeks, check Search Console impressions before starting Phase 2.
