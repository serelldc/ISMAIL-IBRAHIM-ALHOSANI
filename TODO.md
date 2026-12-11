# TODO.md

Statuses: TODO | IN PROGRESS | BLOCKED | DONE — VERIFIED | DONE — UNVERIFIED. Verified = supported by evidence in the conversation (user screenshot or live check).
Last updated: 2026-12-05.

## Pending

| ID | Task | Pri | Status | Depends on | Expected result / Acceptance | Files |
|---|---|---|---|---|---|---|
| T3 | Collect advocate/office/staff photos; add hero/photo section to Interpol page + homepage (replace "[Advocate photo — add when available]" placeholder); upload to GBP | P1 | BLOCKED | photos from advocate | Photos optimized (alt text, 5-lang captions) on pages; uploaded to GBP; no stock/competitor images | interpol-red-notice-extradition-lawyer-dubai.html, index.html |
| T4 | Backlinks: submit to directories (Lawzana, Yellow Pages UAE, Global Law Directories, HG.org, GoodFirms; Gulf Advocates by email) | P2 | BLOCKED (advocate approval not received) | advocate approval | NAP-consistent submissions (hours now daily 9AM–8PM); log each in this file | BACKLINKS_PLAN.md |
| T6 | Decide on Google Ads "Best Interpol Lawyer" card | P3 | BLOCKED | client budget/account | Client decision recorded | — |
| T7 | Refresh performance report PDF for boss with newer GSC numbers | P2 | TODO | none | Interpol_SEO_Update.pdf updated (position 46.7, 150 indexed) | outputs/Interpol_SEO_Update.pdf |
| T8 | Earlier open items: 2GIS reply, legaladviceme.com email, ELAS Legal / londonlegals letters | P2 | BLOCKED/UNKNOWN | advocate review/signature; user status | Status confirmed by user | — |
| T9 | Monitor hub effects in GSC (real-estate, labor, criminal, maritime, /ar/ hubs, Family/IP) | P2 | IN PROGRESS | time | Recheck 2026-12-12 and 2026-12-19; compare vs 2026-12-02 baseline (55 clicks, 4.94K impr, CTR 1.1%, pos 49.6; real estate lawyer dubai 138 impr @93; arbitration lawyers in dubai 97 @95; property lawyer dubai 90 @92; construction defect 91 @8.7) | hubs |
| T10 | GBP description: advocate reviews draft, then apply | P1 | BLOCKED | advocate OK | Description saved in GBP (≤750 chars, no unverifiable claims); opening date only if confirmed | outputs/gbp-description-draft.txt |
| T11 | GBP: add photos; draft + post replies to the 5 reviews | P2 | BLOCKED | photos + advocate OK | Photos live; replies approved before posting | — |
| T12 | (DONE locally D31, pending push) Advocate to verify/correct homepage claims: "10+ years", "1000+ cases", "4 Dubai office" stat, "DIFC & onshore courts", 3 named testimonials (client consent?) | P1 | TODO | advocate answers | Only verified claims remain on site (CLAUDE.md: no invented claims) | index.html + i18n |
| T13 | Advocate to review legal wording in new hubs (e.g., Federal Decree-Law No. 33 of 2021) | P2 | TODO | advocate | Wording confirmed or corrected | labor-employment-law.html, ar hubs, etc. |
| T14 | Revoke all GitHub tokens pasted/used in chat (settings/tokens, as serelldc) | P1 | TODO | user | No active leftover tokens; use fresh token at runtime only | — |
| T15 | Confirm GBP role level (Owner vs Manager) for advo@ in Business Profile settings → Managers; if Manager, request/transfer to Primary owner | P2 | TODO | GBP processing (up to 5 days from 2026-11-25) | advo@ = Primary owner | — |
| T16 | Optional: clean 1 old 404 (`www…/book-online`) — no action needed, will drop out; 3 redirect URLs are normal | P3 | DONE — no action | — | — | — |

Priority notes: no P0. Keep NAP identical everywhere: Salem Building (Garhoud Star), Al Garhoud, Office 317, 3rd Floor, Dubai; +971 50 338 9154; advo@ismailibrahimalhos.com; hours daily 9:00–20:00; DET 1210668.

## Done

| ID | Task | Status | Evidence |
|---|---|---|---|
| D1 | GSC ownership via DNS TXT | DONE — VERIFIED | User screenshot "verified owner" |
| D2 | Interpol practice page live, `.box` div fix | DONE — VERIFIED | User confirmed rendering |
| D3 | Interpol blog guide created | DONE — VERIFIED | Commit e399070; now indexed (4 clicks/150 impr in 28d to 2026-11-18) |
| D4 | Internal links on criminal hub + 6 sibling pages, blog card, sitemap, hreflang fix, FAQ schema | DONE — VERIFIED | 2026-10-09 audit; commit 95c1120 |
| D5 | Family/IP hub content + FAQ schema | DONE — VERIFIED | Commit 2042ce2 |
| D6 | Indexing requests (Interpol page, guide, family-law, IP) | DONE — VERIFIED | GSC: Interpol practice page ~654 impressions (28d to 2026-11-18); no "crawled/discovered – not indexed" pages |
| D7 | GBP support-case draft | DONE — SUPERSEDED | Not needed; ownership claimed via verification (D12) |
| D8 | Mockup of Interpol Google result card | DONE — VERIFIED | Shown in chat |
| D9 | T1 audit: repo vs handover docs | DONE — VERIFIED | 2026-10-09 audit |
| D10 | New static Arabic hubs `/ar/real-estate-law.html`, `/ar/labor-employment-law.html` + hreflang + sitemap | DONE — VERIFIED | Commit 690ba6c; live; /ar/real-estate-law got 46 impressions/1 click by 2026-11-18 |
| D11 | Expanded hubs: labor, criminal, maritime, real-estate (intro + FAQs + FAQPage schema + related guides, 5 langs where applicable) | DONE — VERIFIED | Commit 91df5a4; indexing requested for all |
| D12 | GBP ownership: access request 2026-11-17 (no reply from former-staff owner) → verified by SMS to 050 338 9154 on 2026-11-25; advo@ now manages profile | DONE — VERIFIED (role level to confirm, T15) | Chrome screenshots: "You're now verified", management controls visible |
| D13 | GBP cleanup: hours daily 9–20, services pruned (removed non-offered) + added Family, Probate, Arbitration, Labor, Construction, Banking, Sports, Real estate; **website fixed from alhosanilawyers.com → ismailibrahimalhos.com** | DONE — VERIFIED | Edit pages in Chrome; website confirmed correct in Incognito (public panel cache lag in normal browser) |
| D14 | Website hours changed to "Every day, 9:00 AM – 8:00 PM" (5 languages + JSON-LD openingHoursSpecification Mon–Sun 09:00–20:00) on index.html + ar/index.html | DONE — VERIFIED | Commit 7a5a045; live fetch showed new hours |
| D15 | GSC status checks 2026-11-20 and 2026-11-25 | DONE — VERIFIED | 28d to 11-23: 69 clicks, 4.53K impr, CTR 1.5%, avg position 46.7 (56.1 early Oct → 49.8 Nov 15 → 47.5 Nov 18 → 46.7); 150 indexed / 5 not indexed (3 redirect, 1 404, 1 canonical — all normal) |
| D16 | arbitration.html expanded: intro (h2_about/p1/p2), 4 FAQs + FAQPage schema, related list (construction/sports arbitration, construction law), new title/meta, 5-lang i18n parity, sitemap lastmod 2026-11-30. Local edit; QC passed (HTML balance, JSON-LD, i18n, links) | DONE — UNVERIFIED (not pushed/live yet) | Awaiting user commit/push, then GSC indexing request ~60s after deploy; advocate to review legal wording (Federal Law No. 6 of 2018; DIFC-LCIA naming on sv1 may be outdated) |
| D17 | arbitration.html pushed (3f28b91) + live; GSC indexing requested 2026-12-05 | DONE — VERIFIED | GSC 'Indexing requested' dialog |
| D18 | Real-estate cannibalization fix (local): hub real-estate-law.html retitled 'Property Lawyer in Dubai | Real Estate Law & Tenancy Disputes' + property-lawyer intro/FAQ#5 + link to deep page; real-estate-lawyer-dubai.html retitled 'Real Estate Lawyer in Dubai | RERA, Off-Plan & Property Law' + FAQPage schema (5 FAQs); sitemap lastmod 2026-12-05 | DONE — UNVERIFIED (not pushed) | QC passed; needs push + 2 GSC indexing requests; advocate to review wording |
| D19 | Real-estate fix pushed (92b058f), live, indexing requested for real-estate-law + real-estate-lawyer-dubai | DONE — VERIFIED | Live title check + GSC 'Indexing requested' |
| D20 | (local, not pushed) FAQPage schema added to property-dispute, tenancy-dispute, landlord-tenant, diac-arbitration, international-arbitration, construction-defects pages; construction-defects retitled 'Construction Defects Lawyer in Dubai | Latent Defect Claims' + new meta (page ranked 8.7 for 'online construction defect lawyer', 0 clicks); sitemap lastmod 2026-12-05 | DONE — UNVERIFIED | QC passed; needs push + indexing requests |
| D21 | (local, not pushed) Fixed /ar/ homepage mega-menu: sub-page links were relative so 91 of 106 pointed to non-existent /ar/<page>.html (source of new GSC 404 /ar/family-appeal-lawyer-dubai.html). Now root-absolute except the 17 pages that exist under /ar/ (AR_STATIC_PAGES) | DONE — UNVERIFIED | Script syntax OK; test menu in browser after push; then validate fix of 404 in GSC |
| D22 | Pushed 9a7c578 (FAQ schema on 6 pages, /ar/ menu fix); 106 menu links 200 OK; indexing requested for 7 URLs | DONE — VERIFIED | Live checks + GSC dialogs |
| D23 | (local, not pushed) Hub expansion: construction-law.html and commercial-corporate-law.html (intro, 4 FAQs + FAQPage schema, related links, new title/meta, 5-lang parity); sitemap lastmod 2026-12-08 | DONE — UNVERIFIED | QC passed; advocate to review wording. Remaining thin hubs: inheritance-law (49 words), sports-law (61), civil-law (87) |
| D24 | construction-law + commercial-corporate-law pushed (2c0bb8b), live, indexing requested | DONE — VERIFIED | Live check + GSC dialogs |
| D25 | (local, not pushed) Hubs expanded: inheritance-law, civil-law, banking-law (5-lang i18n) and sports-law (English-only like its existing page): intro, 4 FAQs + FAQPage schema, related links, new title/meta; sitemap lastmod 2026-12-09. All 14 hubs now have FAQ content | DONE — UNVERIFIED | QC passed; push + 4 indexing requests; advocate review of wording |
| D26 | inheritance/civil/banking/sports hubs pushed, live, indexing requested (4) | DONE — VERIFIED | Live check + GSC dialogs |
| D27 | (local, not pushed) New guide real-estate-lawyer-how-to-choose-dubai-guide.html (Article+FAQPage+BreadcrumbList, 5 langs), blog.html card10, sitemap entry (+blog lastmod), links from real-estate-lawyer-dubai.html (rel5) and real-estate-law.html intro | DONE — UNVERIFIED | QC passed; push + request indexing for guide, blog, real-estate-lawyer-dubai, real-estate-law; advocate review. Next guides: arbitration process, construction defects |
| D28 | Guide 1 (real-estate lawyer) pushed 58b3c70, live, indexing requested (guide + blog) | DONE — VERIFIED | Live check + GSC dialogs |
| D29 | (local, not pushed) Guide 2: how-arbitration-works-dubai-guide.html (Article+FAQPage+BreadcrumbList, 5 langs), blog card11, sitemap entry, link from arbitration.html related list (rel4) | DONE — UNVERIFIED | QC passed; push, then request indexing for guide, blog, arbitration. Next: construction-defects guide |
| D30 | Guide 2 (arbitration) pushed 02a147a, live, indexing requested | DONE — VERIFIED | Live check + GSC dialog |
| D31 | (local, not pushed) T12 homepage claims removed on index.html + ar/index.html per owner decision: stats now '5 languages / 14 practice areas / Ministry of Justice licensed'; removed 10+ years, 1000+ cases, 4 Dubai office, DIFC & onshore courts (stats + about text, 5 langs), the 3 named testimonials section + nav link + dead i18n keys. Placeholder photo span was already hidden. Still unverified: 'registered with / licensed by UAE Ministry of Justice' wording | DONE — UNVERIFIED | JS/HTML/JSON-LD QC passed; push, check homepage layout (3 stats) on live, request indexing / and /ar/ |
| D32 | (local, not pushed) Guide 3: construction-defects-what-to-do-dubai-guide.html (Article+FAQPage+BreadcrumbList, 5 langs, no statute cite), blog card12, sitemap entry (+lastmods), links from construction-defects-liability-lawyer-dubai.html (rel5_t) and construction-law.html (rel4) | DONE — UNVERIFIED | QC passed (JSON-LD, i18n parity, div/p balance, links); push, wait ~60s, request indexing for guide + blog + defects page |
| D33 | (local, not pushed) Replaced unverified "Ministry of Justice licensed/registered" and "authorized to practice before UAE courts" on index.html + ar/index.html (stats_licensed, about_para1, why1_title/desc, 5 langs) with DET-licensed wording based on supplied DET Professional License No. 1210668 (activities: Legal Consultants; Lawyers & Advocates; copy expires 26/07/2026 — request renewed copy) | DONE — UNVERIFIED | JS syntax + i18n parity QC passed; push, then request indexing / and /ar/ |
| D34 | (local, not pushed) Guides 4+5: copyright-lawyer-when-to-hire-dubai-guide.html and how-probate-works-dubai-guide.html (Article+FAQPage+Breadcrumb, 5 langs, no statute cites), blog cards 13/14, sitemap, links from copyright-lawyer-dubai.html, probate-lawyer-dubai.html, inheritance-law.html, intellectual-property-law.html | DONE — UNVERIFIED | QC passed; push, wait ~60s, request indexing for both guides + blog + 4 linking pages |
