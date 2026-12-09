# Info Media — source-backed 10-minute knowledge reels

This is a **review-stage prototype**, not a medically certified source or production app. It includes 17 curated educational records across cybersecurity, IT jobs, business jobs, finance, history, book wisdom, digital literacy, spirituality, plants and traditional knowledge.

## Run
```bash
python -m http.server 8000
```
Visit http://localhost:8000. The app loads the two JSON files via fetch, so opening index.html through file:// will not work. No credentials or paid APIs are required.

## Included
- Swipe/keyboard-accessible reels, search and category filters
- 10-minute active-session timer and local progress storage
- Bookmarks, quiz recall, source hyperlinks, sharing
- Separate consultation-only safety notices for Ayurveda/plants and historical-scriptural context
- Careers coverage: cybersecurity analyst, software developer, QA, systems/business analysis

## Provenance and editorial standards
1. Every published factual record should link to a traceable original source.
2. Prefer primary institutions (NIST, CERN, WHO, NCCIH, BLS, FDA, RBI, Ministry of Ayush) and clearly distinguish region-specific guidance.
3. `source-backed` means a supporting institutional source was attached, **not** that a third-party organization independently certified the exact claim. Before production publishing, editors must open every linked page, confirm exact passage, content reuse permissions, dates, geographic scope, and add source-specific review notes.
4. `editorial` items reflect guidance or interpretive context, not proven factual claims.
5. No automatic medical recommendations, herbal treatment choices, dosages or diagnosis. Traditional knowledge and Rigvedic heritage must not be represented as clinical proof. Consult qualified healthcare professionals.
6. Do not scrape or republish copyrighted video, podcast or book material without permission. Use original explanations and licensed embeds.
7. Jobs content teaches role fundamentals. **It does not imply any live opening in India.** Live vacancy search and current Indian salary data are future integrations.
8. Historical events use event year, not the year of a webpage's latest update.

## Next milestones
- Editorial evidence-level fields, verification logs and dated source checks
- Admin review queue and content moderation
- Authenticated persistence and user privacy controls
- Real short videos with licensed assets and captions
- Scheduled source rechecks and safely permissioned ingest pipeline
- Playwright tests and accessibility audit
- Localized India IT/cyber/business career guides

No automatic publishing or production deployment is configured.
