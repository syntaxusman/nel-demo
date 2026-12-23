# Design preview: NEL and Damian McCarthy homepages

Client review demo prepared by Design Ally Ltd. **Revision 2** (21 December 2026), with **Revision 3** for Damian's site (23 December 2026), made after the client's second round of feedback (15 to 16 December). This is the final design round for the homepages.

| Folder | Site | Test link |
| --- | --- | --- |
| `nel/` | Nationwide Employment Lawyers homepage | https://neldemo.web-testlink.com |
| `damian/` | Damian McCarthy homepage (personal site) | https://damian.web-testlink.com |

Each folder is a self-contained static site: `index.html` plus an `img/` folder. No build step and no dependencies. Fonts load from Google Fonts. The request-contact forms and the time-limit checker run in the browser only and send nothing.

## Before you deploy: checklist

- [ ] **Same layout as Revision 1.** Deploy the **contents** of `nel/` to the neldemo test link, and the **contents** of `damian/` to the damian test link, so each `index.html` sits at the root of its subdomain with its `img/` folder beside it.
- [ ] **Upload the `img/` folders, including the new photos.** NEL: `nel/img/nel-team.jpg` and `nel/img/damian-portrait.jpg` (new, used in the navy Senior Advocate section). Damian: `damian/img/damian-hero.jpg` and `damian/img/damian-hero-sq.jpg` (new wooden-background photo; the square one is used on phones). `damian-portrait.jpg` is no longer used on Damian's site: delete it from that test folder.
- [ ] **Keep both pages out of Google.** Each `index.html` already has `<meta name="robots" content="noindex, nofollow">` in its `<head>`. Do not remove it. If you can, password-protect the test folders as well.
- [ ] **Clear any cache** on the test server (and Cloudflare, if used) so the client sees the new version, not the old dark design.
- [ ] **Check both links on a phone** after deploying: the menu button, a dropdown, the time-limit checker and the request-contact form. On NEL, check the phone number shows in the navy bar at the top.

## Deploying to the test links

1. Delete the old files from both test folders.
2. Upload everything inside `nel/` to the neldemo folder.
3. Upload everything inside `damian/` to the damian folder.
4. Open both links in a private browser window and run through the checklist above.
5. Tell Ahmed when it's live, so the client can be messaged.

## Damian's inner pages: stage 1 (23 December 2026)

The first two inner pages for `damian/` are in. More follow in the same style (7 more law pages, How I can help, Cases, Endorsements, Fees, FAQ, Contact, Articles, Legal).

| File | Page | Link on the test site |
| --- | --- | --- |
| `damian/index.html` | Homepage (menu and footer now link to the two new pages) | https://damian.web-testlink.com |
| `damian/profile.html` | Profile | https://damian.web-testlink.com/profile.html |
| `damian/whistleblowing.html` | Whistleblowing (first law page, the template for the other 7) | https://damian.web-testlink.com/whistleblowing.html |
| `damian/img/damian-portrait.jpg` | Photo used on Profile (re-added) | |

**Deploy:** upload these four files to the Damian test folder, keeping `img/` beside the HTML files. Nothing else changes. NEL is untouched.

**Notes for the dev team:**
- Links to pages that are not built yet are still dead `#` links on purpose. Links between built pages (homepage, Profile, Whistleblowing) work.
- Every inner page shares one header, footer and style, copied from the homepage. In WordPress, build these as one theme header/footer and reusable blocks: page header with "At a glance" box, sticky "On this page" list, numbered sections, cards, ladder, callouts, time-limit checker, "How I help" band, related pages, contact band.
- Page content is **draft for Damian's approval**, especially the legal statements (time limits, interim relief, good faith). Do not change wording without checking with Ahmed.
- Each page keeps `noindex, nofollow` until launch.

## What changed in Revision 3 (Damian's site only, 23 December 2026)

Client feedback round 3 on `damian/` only. NEL is unchanged (its feedback is still to come). Only `damian/index.html` changed; no new images.

- **iPad fix:** at iPad widths (601 to 1100px) the hero now stacks: the wide wooden-background photo on top, text below on navy. The logo is bigger on iPad. Check on a real iPad in portrait and landscape.
- Logo second line now reads "Senior Advocate • Employment Law" (box is wider).
- **Service rating pill** (5 gold stars, "5.0") at the top of the hero. **Placeholder:** the client still has to send the link to the real reviews. Until then it is an inert `#` link. Do not launch it without a real review source.
- New hero headline "A tough, skilful and extremely effective advocate", new intro and supporting text; "How I run a case" button removed; figures row now "35 years experience".
- The Slater and Gordon quote is now its own section straight after the hero; "What is a Senior Advocate and why does it matter?" follows it. 35 years used everywhere.
- "Specialist areas of law" (was "Where I can help"), new intro text, and section intros now line up with the top of their titles.
- Whistleblowing and Discrimination cards reworded; "Security services staff" tag added.
- FAQ "How quickly will you contact me?" removed.
- Contact: "five quick questions"; free advice (ACAS, Citizens Advice, LawWorks) is now its own box.

## What changed in Revision 2

Both sites:
- New box-style logos drawn in code (SVG inside the HTML, no image file). Damian's is redrawn from his current logo; NEL's is a new draft to match. **NEL's logo is a draft for approval only.**
- More shades of blue across sections, plus hover and scroll effects: cards fill navy on hover, photos zoom gently on scroll, process line draws in.
- "Request contact" form at the bottom of the page replaces the pop-up enquiry and the date/time booking. It asks for email and mobile (both required), screens by earnings and insurance, and points people with little money to free advice (ACAS, Citizens Advice, LawWorks).
- New "Check your time limit" tool: enter a date, it shows the usual deadline (6 months less a day from 1 October 2026, 3 months less a day before) and days left. **Awaiting Damian's approval of the wording and logic.**
- Fix: moving the mouse quickly from one dropdown to the next no longer closes the new one.

NEL homepage:
- Phone number always visible in a navy bar at the top (it was hidden on laptops in Revision 1).
- "Case studies" dropdown and section; scrolling strip of employer types; Damian's photo in the Senior Advocate section.
- Good-fit threshold in the form: £70k+ earnings or legal expenses insurance.

Damian homepage:
- Full-width hero with the wooden-background photo and a longer opening paragraph.
- Slater and Gordon quote in its own large box; Whistleblowing and Discrimination as two equal, bold cards.
- "What other lawyers say" now comes before "How I run your case", with shaded boxes.
- Lower-budget enquiries are pointed to NEL (inert link) and free advice. Good fit: £100k+ or insurance.

## What changed in Revision 1

Both sites:
- New light palette shared by both sites: white and pale blue backgrounds, deep navy text, one blue accent, navy footer. The old dark hero, moving ribbons, marquee and rotating text are removed.
- Dropdown menus (desktop) and tap-to-open sections in the mobile menu.
- Real photos in the hero (see notes below).
- Employment Tribunal time limits updated to six months for problems on or after 1 October 2026 (three months for earlier ones). The enquiry forms flag urgent cases on the same basis.
- Proper page titles, meta descriptions and noindex.

NEL homepage:
- Calmer layout with fewer sections: claims, sectors, "Most firms advise, then hand you to a barrister", experience, how it works, fees, latest articles, time limits, contact.

Damian homepage:
- New portrait-led hero, followed immediately by "What a Senior Advocate does" (the client asked for this explanation at the start).
- The callback booking marks enquiries under £100k without legal expenses insurance as "Refer to NEL", matching the client's two-tier setup.

## Notes for the dev team

- **Homepages only.** Every link to an inner page (menu items, footer links, article cards) is deliberately a dead `#` link: it looks and behaves like a link but keeps the visitor on the homepage. Inner pages are built after the homepages are approved. Do not point any link at the client's current websites.
- **Photos are temporary and low resolution.** Damian's portrait was cut out of a small banner and the team photo is 607px wide in the original. They are fine for review, but they will look soft on large screens. The client is arranging new photos; swap them in when they arrive, keeping the same file names.
- **Still placeholder:** fee figures, case outcomes, the case selection, the endorsement quotes on Damian's site (only the Slater and Gordon quote is confirmed), the time-limit checker wording, and all regulatory wording. No star ratings are shown until the client provides a real review source. Do not change the FCA statement without written approval from the client.
- The preview bar at the top of each page ("Design preview by Design Ally Ltd") stays on the test links. It comes off at launch.
- Watch for class-name clashes when moving sections into WordPress: two clashes (`.sm`, `.alt`) were found and fixed in this revision.
- The final sites will be built in WordPress, so any effect here must be reproducible there with plain CSS and vanilla JavaScript.
- Do not change anything else in the pages without checking with Ahmed first.
