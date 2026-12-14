# Gold Physiotherapy – Original-photo website + complete editorial blog module (v3)

## Run
Extract the ZIP, place the `goldphysiotherapy` folder in `C:\xampp\htdocs\`, start Apache, then open `http://localhost/goldphysiotherapy/`. MySQL, npm, Composer and a build step are not required. You may also open index.html directly.

## What's new
84 responsive HTML pages (44 existing pages + 40 blog articles), 7 animated hero slides (welcome + 6 service themes), supplied original logo, real clinician photos, 30 service/topic pages, 12-photo gallery with lightbox, bilingual interface, appointment and home visit WhatsApp request forms, local search and filters, responsive navigation, FAQ helper, original photographs throughout. The layout, titles, CTAs, slider transitions, hover effects and animations are HTML/CSS/JS, not image banners.

## V3 blog module
- 40 complete English patient-education articles (8,010 body words in total), plus Hindi summaries and bilingual interface. The full Hindi translations have not been supplied.
- 40 original-photo, 1200 x 630 JPEG editorial covers, search, 8 categories, related articles, reading-time estimates, FAQs, topic-specific safety notes and linked clinical references.
- Every article has an original-photo clinic physiotherapist card for Dr. S.P. Sharma (PT), BPT, with profile and appointment links. He is not represented as the author or reviewer of unapproved drafts.
- Six share links per article (WhatsApp, Facebook, LinkedIn, X, Telegram, email), copy link and supported-device native sharing. The planned URLs point to https://goldphysiotherapy.com/blog/<slug>.html; they are not live until an approved export is deployed. Draft sharing shows a warning before external share dialogs. No automatic social publishing. For Instagram, copy the link and use a supported Instagram link-sharing feature manually.
- A local-only Apache 2.4 restriction (.htaccess) is provided for the preview package. It requires AllowOverride AuthConfig or All. File-based local preview is also possible. Do not upload the entire preview ZIP to a public host. Use the approved export workflow in BLOG_APPROVAL_GUIDE.md. No public deployment has been performed.
- All 40 draft articles use noindex/nofollow. No clinical review has been recorded. Approval metadata must come from the actual reviewer.
- Browse locally at http://localhost/goldphysiotherapy/blogs.html.

## Images
41 original source photos were visually reviewed; 19 distinct photos were selected for their poses and framing. `content/photo-manifest.json` maps the source filename, usage, resolution and optimized files. Photos have only been oriented, resized and compressed. No facial alterations and no synthetic treatment scenes. Three WebP variants (480, 960, 1440 pixel widths) are included for each selection. The full uploaded logo is copied unchanged, with a small favicon derivative. Photos show portraits, consultation settings, clinic signage and spine model education; they do not depict actual treatment outcomes or home visits. Confirm authorization to publish all selected material.

## Code
- `index.html` contains the hero copy and slide data.
- `assets/style.css` contains all responsive designs and animation styles.
- `assets/app.js` implements slider, language toggle, filtering, gallery, form validation and WhatsApp handoff.
- `assets/site-config.js` can configure optional approved videos. No videos are supplied.
- `services/*.html` contains 30 service/topic pages. `content/editorial-queue.json` tracks 40 complete article drafts awaiting clinical review. `editorial/articles.json` contains editable content, and `assets/blog.css` / `assets/blog.js` contain the blog layout and functionality.

## Important scope
This is a public frontend, not a database-backed healthcare platform. WhatsApp links use +91 7870476444 and create a prefilled request; no automatic messages or bookings are confirmed. The patient portal is an explanatory placeholder; admin dashboard, authenticated portals, live scheduling, AI provider, billing, clinical data and WhatsApp Business API automation are not connected. No real patient records are collected or stored. Only confirmed services should be published. Clinic hours, fees, reviews, official social links, legal pages and medical content require clinic verification. The site retains staging noindex metadata. Use HTTPS and complete appropriate review before deployment.

## Tests
See TEST_REPORT.json for the V2 checks and BLOG_TEST_REPORT.json for the V3 checks actually executed. The new module was statically checked across all 84 website pages; representative desktop/mobile blog layouts and interactions were tested in an in-memory Chromium preview. Live WhatsApp delivery, XAMPP deployment on the target device, production security and external services require independent testing.

## V4 clinic photos
25 uploaded clinic photographs reviewed; 10 selected and 15 similar/signage-heavy views omitted. Added 30 optimized responsive WebP files, clinic entrance, treatment rooms and equipment in Home, About, Contact, Gallery, five service pages and four related blog articles. Existing 12 doctor gallery photographs preserved (22 gallery photographs total). See `content/clinic-photo-manifest.json` for full source mapping. Photos are resized/compressed, not synthetic; device model and treatment capabilities are not asserted. Confirm permission and signage accuracy before publishing. Prior local-only review and clinical approval restrictions remain.
