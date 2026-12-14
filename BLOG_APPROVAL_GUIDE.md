# Blog review, editing and publication

## Open the local preview
Extract the folder to `C:\xampp\htdocs\goldphysiotherapy` (back up the previous version), start Apache and open `http://localhost/goldphysiotherapy/blogs.html`. No database or API credentials are required. The preview is restricted to local access on Apache 2.4 when .htaccess authorization overrides are enabled. Do not rely on noindex as security. Do not place the review ZIP on a public host.

## Edit articles
The structured source file is `editorial/articles.json` (UTF-8). Each record contains title, slug, category, body sections, safety note, FAQ, Hindi summary, reference links, photo and draft status. Keep slugs unique and do not change live slugs without redirects. Edit the content carefully and verify all references and statements with a qualified clinician. If a title is changed, update its cover in assets/media/blog/ as well. The included HTML can be read or edited directly, but rebuilding overwrites generated pages from the JSON and templates. The reusable profile markup is in `editorial/build_blogs.py`; the full profile page is `physiotherapist.html`.

## Regenerate local preview
Optional: install Python 3.9+ if it is not already present, then run from the website folder:
```
python editorial/build_blogs.py
```
The ordinary local preview does not need Python. Regeneration uses only the standard library.

## Clinical approval and publication (after real review)
`editorial/approvals.json` starts as an empty object. Do not add approvals until a real qualified reviewer has read the complete article. For each approved slug, add an entry in this structure, substituting the real reviewer and real dates (YYYY-MM-DD):
```
{
  "what-is-physiotherapy": {
    "approved": true,
    "reviewer": "ACTUAL CLINICAL REVIEWER NAME",
    "review_date": "YYYY-MM-DD",
    "publish_date": "YYYY-MM-DD"
  }
}
```
This is an example structure, not a recorded approval. The builder validates the dates and does not publish any unapproved article. After approval, create a NEW directory outside the preview website folder:
```
python editorial/build_blogs.py --export "C:\xampp\htdocs\gold-approved" --base-url https://goldphysiotherapy.com/
```
The export includes only approved blog pages, related article links, listing cards, covers, social metadata and blog sitemap. It omits the editorial source and draft restrictions. It does not approve other site pages, legal policies, or services; those still need review. Deploy only the approved export to your configured HTTPS hosting after completing the remaining checks. Verify actual article URLs, social card previews, share dialogs and contact details on the target host. The website currently has no authenticated CMS or admin dashboard; the workflow is file-based.

## Share links
Article-level social URLs are generated from the configured public site base. In local preview they are planned, not public live links. The share buttons open the relevant platform composer; the visitor must choose to send or post. For Instagram/other apps, copy the public URL or use the native share sheet if supported. Social platforms may cache link previews. No external social credentials, automatic posting or analytics are included. Never add health details or patient identifiers to the share URLs.
