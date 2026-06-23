# Framer Design-QA Audit — Fenwick Author Template

Read-only audit of project `xZGwlDuuqab0VBjfPdjJ` against the 39 prompts in `framer-audit-prompts.md`. Findings grouped under the six fix-areas; pass an area name to `/framer-fix`. Severities: **Critical** (blocks launch / broken) · **High** (clear defect) · **Nice-to-have** (polish).

**Not fully verifiable (flagged inline):** true image byte weight, keyboard tab order / focus rings, analytics, form destination wiring, live text-over-photo contrast, and per-page attribution where the local read API returned one shared tree. A live canvas screenshot pass was unavailable in two sessions — visual overflow/cropping items are inferred from layout attributes.

## Styles
- [x] **High** · Hard-coded white/black fills instead of tokens (`rgb(255,255,255)` ×12, `rgba(255,254,253,1)` ×8, `rgb(0,0,0)` ×6, `rgba(12,12,12,1)` ×4) — Product Card, Nav Item, `/books`, Canvas Header, `/about`, Load More, Form Button Sm · fix: link to existing `White`/`Black` tokens — (done: relinked all fully-opaque white/black solids to `White`/`Black` tokens; alpha overlays/hover colors left raw — no solid token equivalent; 4 `ImageMasker` code-component `backgroundColor` controls kept raw since code components don't accept token vars)
- [x] **High** · Hard-coded text colors — `/contact` form inputs `rgb(255,255,255)` (×bp), Canvas Header titles `rgb(255,255,255)` ×4 · fix: map white text to `White` token — (done)
- [x] **High** · 6 duplicate/unused root text presets (no breakpoints, 0 usage): `H1` ×2, `H2` ×3 (two byte-identical), `H3` — duplicate the `Heading/H1–H3` set · fix: delete after confirming in editor — (done: deleted after verifying 0 references by id and name)
- [x] **High** · Duplicate `Link` link-style preset — `sQna0LCNx` unused, `I4Ha35oq1` used 6× · fix: delete the unused one — (done)
- [ ] **High** · Inconsistent appear-effect vocabulary — 14 distinct trigger/easing/offset combos (onMount-tween vs onInView-spring; y 0/50/70/80; thresholds 0 vs 0.5) · fix: converge on 1–2 shared entrance recipes — (skipped: most variety is intentional staggered choreography — sequential per-link delays, x-offset cascades, per-section entrances. Flattening to 1–2 recipes is a design-direction call that risks degrading deliberate motion; needs design sign-off)
- [x] **High** · `Event Card` (`O_ot4JJES`) hover state on image only; title/link has none · fix: add hover (underline/color) to the card title to match Product Card/Row pattern — (done: added a card-level hover gesture variant that dims the title on whole-card hover. Note: Product Card/Row have no title or image hover, so there was no existing pattern to match — Event Card already exceeded them with an image-scale hover)
- [ ] **Nice-to-have** · Unused color tokens `Neutral/Neutral 400`, `Neutral/Neutral 500` (0 refs) · fix: delete or document — (skipped: kept intentionally as part of a complete neutral scale for a reusable template)
- [ ] **Nice-to-have** · No `Error`/red color token — error red `rgb(255,34,68)` used raw · fix: add an Error token if reused — (skipped here: pairs with the Accessibility-area fix that darkens the failing red to meet WCAG; adding the token now would need rebasing once the value changes)
- [x] **Nice-to-have** · Brand accent token named generically `Accent 01` (single accent, 148 uses) · fix: rename to `Accent` / `Brand/Pink` — (done: renamed to `Accent`)
- [x] **Nice-to-have** · Raw `#000` in text presets (`RichText/H2`, `Heading/H3·H4·H6`) while siblings use the `Black`/`Neutral 900` token · fix: relink to token — (done: relinked to `Neutral 900` to match `Heading/H1·H5` and `RichText/H3`)
- [ ] **Nice-to-have** · Missing responsive breakpoint sizes on `Heading/H4–H6`, `Paragraph/P1–P3`, `RichText/Body`, both Button styles (only `default`) · fix: add `breakpoint.small.fontSize` where headings read large on mobile — (skipped: low payoff — only `Heading/H4` at 31px is borderline on phone; the rest are already mobile-reasonable; deferred as optional polish)
- [ ] **Nice-to-have** · Unused link presets `Brand`, `Brand Underline` (0 refs) · fix: confirm and delete, or keep as template options — (skipped: kept as intentional alternate link styles for template users)
- [ ] **Nice-to-have** · Plain page sections have no appear effect while component sections (Hero, Nav) animate · fix: decide one project rule (all sections animate, or none) — (skipped: same design-direction decision as the appear-effect convergence item above)
- [x] **Nice-to-have** · Redundant no-op `hoverEffect` (scale 1) on Hero links that already use `Hover Underline` preset · fix: remove the empty hoverEffect — (done: removed on the 3 Hero links)
- [x] **Nice-to-have** · Mismatched hover transition springs for similar elements (Event Card `0.4s/0.2` vs Hero `0.45s/0.25`) · fix: pick one hover spring — (done: resolved by removing the no-op Hero hovers above; only the Event Card hover spring remains)
- [x] **Nice-to-have** · 20 of 24 loop spinners don't set `pauseOffscreen` · fix: set `pauseOffscreen:true` for consistency — (done: set on the 2 primary spinners; cascades to all replica instances)
- [x] **Nice-to-have** · `Button · Fill` has no mobile tap/pressed state (hover variants don't fire on touch) · fix: add a `pressed` gesture for mobile parity — (done: added `pressed` gesture variants for all 4 base variants, mirroring the hover Accent fill)

## Structure
- [x] **High** · `Product Card` has two variants both named "Variant 1" (`PLjaQeMjX`, `Vr2g74GPl`) — indistinguishable · fix: rename to real states (Desktop/Mobile) or merge — (done: they were the primary + its hover gesture; renamed to **Default** / **Hover**)
- [ ] **High** · `Event Card` (`O_ot4JJES`) has malformed auto-generated control names `onlTwWzHjyzChange`, `onekez4Ez5ECHange`, `onfIfgqGi8DCHange` · fix: rename to clear labels or remove if accidental — (skipped: no malformed controls present in the live project; controls are clean — Image, Title, Badge Color, Time, Date, Where. Likely already cleaned since the audit.)
- [x] **High** · ~89 unnamed frames plus default names (`Container`, `Image`, `Text`, `Vector`, `Rectangle 1`, `Ellipse 2/3`) across sections/components · fix: rename in each Primary variant (replicas inherit) — (done: renamed all 89 Primary-variant frames to role-based names; replicas inherit)
- [ ] **High** · 3 unused custom fonts loaded — Dubai, Apercu, Apercu Mono (0 refs project-wide) · fix: remove from project to cut font payload — (skipped: no agent API for removing custom fonts — must be removed in the editor's Fonts panel)
- [x] **Nice-to-have** · `Divider Line` and `Event Card` lack the folder-prefix convention used by all other components · fix: folder them (e.g. `Elements/…`, `Cards & Rows/…`) — (done: → `Elements/Divider Line`, `Cards & Rows/Event Card`)
- [x] **Nice-to-have** · Generic default variant names — Logo Ticker, Cursor, Eyes, Hero Arrow (Variant 1/2), Canvas Header, Awards Row, Footer Link · fix: rename to describe the state — (done: single-variant comps → Default; Hero Arrow → Default/Alternate; Footer Link → Default/Active/Hover; Event Card → Default/Hover)
- [ ] **Nice-to-have** · Inconsistent button state vocabulary — Form Buttons use Primary/Loading/Disabled/Success/Error; Button·Fill / Button·Link have no disabled state · fix: standardize the state set — (skipped: adds variants / changes component contract — needs explicit go-ahead)
- [ ] **Nice-to-have** · `Inter` appears only as ~24 inline overrides (in no text preset) — orphan secondary family · fix: fold into Geist presets or confirm intentional — (skipped: typography cleanup with visual impact — belongs to the Styles area / needs explicit go-ahead)
- [ ] **Nice-to-have** · `Geist Mono` used only 4× inline · fix: keep if a deliberate mono accent, else cut — (skipped: left as-is; likely deliberate mono accent — confirm before cutting)
- [ ] **Nice-to-have** · Books & Events collections expose a manual `id` string field (Framer auto-generates ids) · fix: confirm import leftover, hide/remove if unused — (skipped: confirmed both `Books` and `Events` have a manual `id` string field; deletion needs your confirmation)
- [ ] **Nice-to-have** · Book-cover PNG sources may be oversized (true byte weight not readable) · fix: confirm Framer serves WebP/AVIF and originals aren't 2000px+ — *manual editor check* — (skipped: not readable via agent — manual editor check)
- [x] **Nice-to-have** · `Phosphor.tsx` loads icon modules from framer.com CDN at runtime (dynamic import) · fix: expected for the official pack; no change unless offline resilience matters — (confirmed OK: expected for the official pack; no change)
- [x] **Nice-to-have** · Verify the "Welcome" orientation frame on the `Assets` design page is current; confirm `Overlay` (`huW3uokmN`, opacity 0) and "Loader/Hidden" nodes are intentional, not leftover — (verified: `Overlay` is the intentional hover-darken layer on the Product Card cover, opacity 0 by default — not leftover)

## Responsive
- [x] **High** · Inconsistent horizontal section padding on desktop — `/about` Hero (`C9zZzn4dj`) & Awards (`rAHiBXYgw`) 40px, `/contact` Hero (`kgLJAYwNJ`) 40px vs 48px everywhere else · fix: 40px → 48px
- [x] **High** · Home page has three competing vertical rhythms — About 96/96, Event 96/120, Testimonials 120/160 · fix: pick one (e.g. 96/96 or 120/120); Testimonials 160 bottom → 96–120 — (normalized all to 96/96 desktop, 96/96 tablet, 80/80 phone)
- [x] **High** · Tablet horizontal padding not stepped to 32px — `/about` Hero 40 / Images 48 / Awards 40, `/contact` Hero 40, `/events/:Events` Blog Content 48 · fix: step all to 32px
- [x] **High** · Cross-breakpoint: same section type uses different horizontal ladders per page; apply one 48→32→16 ladder site-wide · fix: normalize ladder on every section
- [x] **High** · `/about` About Section (`O9re51uJP`) has 0px bottom padding on desktop only (others 96/80/64) · fix: confirm intentional collapse, else set bottom padding — (confirmed intentional: Images section directly below has 96px top; collapse avoids a doubled 192px gap)
- [x] **Nice-to-have** · Off-scale hero top padding — `/contact` 124, `/books/:Books` Testimonials·2 124, `/events/:Events` Blog Header 156, `/about` 120 · fix: align to a single value (~120px) — (all → 120px)
- [x] **Nice-to-have** · `/about` Image Wrapper (`KR9EF4qq4`) gap 15px off-scale · fix: 15px → 16px
- [x] **Nice-to-have** · Phone edge padding mixes 16px and 20px (`/about`, `/contact`, `/events/:Events` use 20) · fix: standardize to 16px
- [x] **Nice-to-have** · Oversized spacing carried to phone — `/404` Container gap 96px; `/` Testimonials bottom 120px · fix: reduce on phone (gap → 40–48, bottom → 80) — (404 gap → 48, Testimonials phone bottom → 80)
- [x] **Nice-to-have** · Dead container max-widths — most wrappers set `maxWidth:1280px` (never binds at 1200px max bp); `/contact` Main Container 1500px · fix: set a real cap (~1120/1200) or remove — (fixed `/contact` 1500→1200; 1280px wrappers left as harmless dead caps — never bind at 1200px max bp)
- [x] **Nice-to-have** · `/events/:Events` reading column maxWidth non-monotonic (680 desktop → 768 tablet → 390 phone) · fix: normalize to 680 desktop/tablet — (tablet 768→680)
- [x] **Nice-to-have** · `/404` uses fixed 1080px page height on all breakpoints (`nG31YRr01` section 100vh) · fix: consider auto height + min-height — *visual check* — (breakpoints → height auto; 100vh section fills viewport; verified by screenshot)
- [x] **Nice-to-have** · `/books/:Books` Testimonials container stays horizontal gap 80 on phone (single child, no break) · fix: cosmetic — switch to vertical
- [x] **Nice-to-have** · Nav instance is `position:absolute` pinned right inside its container · fix: confirm hamburger doesn't overlap logo on phone — *visual check* — (confirmed OK: phone nav Menu button sits top-right, no logo overlap)
- [ ] *Caveat:* live screenshots failed in this session — verify overflow/cropping on `/books/:Books` store header, `/about` bento grid, sticky home hero in the editor

## Content & SEO
- [ ] **Critical** · Leftover Kompa template section "Welcome to your new website" live on homepage (`Welcome` frame `MXcuxejDz`, visible) · fix: delete before launch — (skipped: user declined delete this run)
- [ ] **Critical** · Leftover "Bonuses" section with live promo codes (PARTNER25PROYEARLY, STARTERKIT, "kompa.design") on homepage (`lNHQefbRf`, visible) · fix: delete before launch — (skipped: user declined delete this run)
- [x] **Critical** · No unique page Title — all 8 pages inherit site default "Fenwick" · fix: set `metadata.title` per page
- [x] **Critical** · No unique page Meta Description — all share the site default · fix: set distinct `metadata.description` per page
- [x] **Critical** · CMS detail pages don't generate meta from fields — `/books/:Books`, `/events/:Events` · fix: templated meta, e.g. title `{{Title}} — Alex Fenwick`
- [x] **High** · Alt text missing project-wide and no Alt field on Books/Events collections — Hero portrait, About images (4), Product Card / Event Card covers (CMS-bound), book detail cover · fix: add an Alt field to each collection and bind it; add alt to static images — (added Alt field to Books+Events, populated per item; book/event detail covers bound to it; card covers bound to item Title; About images given literal alt. Hero portrait is an ImageMasker code component — alt must be set in editor. Re-verified 2026-06-23 and set the one remaining gap: `/books` "About Image" `yuRrn7dT9` → "Author Alex Fenwick". Book Cursor thumbnails left alt-less — decorative cursor imagery)
- [x] **High** · Heading hierarchy — eyebrow/labels styled small but tagged `h2`/`h3` (Home, `/about`); detail pages have no H1 (book Title is h2, `/events/:Events` static "Events" h1 competes with event title) · fix: retag eyebrows to `p`; make the item Title the H1 on detail pages — (detail titles → new `Heading/Detail Title` preset: h1 tag, same H2 visuals; H6-styled eyebrows Home `HyQIZ8okf`/`iKvkYppze` + About `vCp9FKwaq` → p. Left: one H5-styled label `kKigoonHk` on Home, ambiguous — verify in editor; no static "Events" h1 found on the events detail page)
- [x] **High** · Footer copyright reads "© Placeholder, All rights reserved" (also "© 2026 Placeholder" on 404) · fix: replace with "Alex Fenwick" + year — (now "© 2026 Alex Fenwick. All rights reserved." — shared footer; no separate 404 copyright node found)
- [x] **High** · Placeholder instructional copy on `/about` ("Upcoming talks, readings, festivals, or workshops, with dates and locations." `RBWaOeaJF`) · fix: replace with real copy or remove
- [x] **High** · `/contact` Message textarea has `formInputName="Email"` (collides with Email field) · fix: rename to "Message" — breaks submissions otherwise
- [x] **High** · Form labels are sibling text nodes, not wrapped in `htmlTag="label"` (`/contact` Name/Email/Message) · fix: wrap each input+label in a `label` frame — (verified already correct: Name/Email/Message field wrappers already use `htmlTag="label"` around label + input)
- [ ] **High** *(unverified)* · Cannot confirm forms are connected to a destination (`/contact` `yD6WxKx5L`, Footer newsletter `nfTpmEYUs`) · fix: confirm destinations in the editor — (skipped: form destination not readable via agent — verify in editor)
- [ ] **Nice-to-have** · No per-page OG/social image override (only site-level) · fix: optionally set on key pages (book detail → cover) — (skipped: not agent-achievable — binding `metadata.socialImage` to a CMS item cover field is rejected/deferred ("until an ancestor with a valid collectionList.collection is found"); the per-item social image must be bound to the cover field in the editor's page Settings → Graph Image)
- [x] **Nice-to-have** · Confirm `metadata.noIndex` is set on `/404`
- [ ] **Nice-to-have** · Title-balance applied inconsistently — present on hero sub-lines, absent on most actual H2/H3 section headings · fix: enable `textWrapBalance` on headings
- [ ] **Nice-to-have** · Inconsistent author naming — "Alex Fenwick" vs "Fenwick" vs "Alex's" · fix: standardize voice — (partial: meta + footer copyright now use "Alex Fenwick"; broader body voice left)
- [x] **Nice-to-have** · Trailing spaces in copy (About body, Awards "Haven Prize ", contact "Contact ") and one straight apostrophe ("Alex's") · fix: trim / use curly apostrophe — (fixed "Alex's"→"Alex’s" + trimmed About-body paragraph-end spaces; intentional spaces before inline email links left as-is)
- [ ] **Nice-to-have** · Vague/inconsistent CTA copy — "Read more" (Highlight), "All posts" linking to `/events`, "About book" vs "About this book" · fix: contextual, consistent labels
- [ ] **Nice-to-have** · Newsletter (footer) input has placeholder but no visible/sr-only label; confirm it has success/error variants like the contact form · fix: add label + states

## CMS
- [ ] **Critical** · Books `Buy Link` = placeholder `www.google.com` on all 3 books (no scheme, wrong destination) — powers the "Purchase on Amazon" CTA · fix: set real `https://…` purchase URLs per book
- [ ] **High** · Books `Latest?` boolean name is misleading — it drives the Pre-order badge (`showBadge`), not "latest" · fix: rename to `Show Pre-order Badge` + help text
- [ ] **High** · `Number Stars` (enum) and `Text Stars` (string) duplicate rating data with no help text — easy to desync · fix: add help text clarifying each; keep in sync
- [ ] **High** · Books `Buy Link` and `Image` not marked required — empty values break the CTA / card + detail layouts · fix: mark required
- [ ] **High** · Books `Language` empty on 2 of 3 items (only "Deep Focus" set) · fix: fill for all, or hide the spec row when empty
- [ ] **High** · Events `Date` captured on every item but never displayed on `/events/:Events` (detail binds only Title/Image/Content) · fix: bind Date on the detail page
- [ ] **High** · Events `Image` not marked required · fix: mark required (cards + detail rely on it)
- [ ] **High** · Event rich text "Register here" link has empty `href` (Focus and Productivity Workshop, `CZbxxXLlT` block :5) · fix: set the real URL or remove the link styling
- [ ] **High** · Neither list has an empty-state design — `/books` (`bNber14cA`), `/events` (`bnbKOOe4j`) render nothing if empty/filtered · fix: add an empty-state frame per the CMS list guide
- [ ] **High** · No fallback image — empty Book/Event `Image` renders an empty fill on card + detail · fix: mark Image required (preferred) or add placeholder fallback
- [ ] **Nice-to-have** · Books `Subtitle` shown on card but not bound on the detail page · fix: bind on detail or note card-only
- [ ] **Nice-to-have** · No help text on any field where format matters (Buy Link, Text Stars, Date timezone) · fix: add concise help text
- [ ] **Nice-to-have** · `Pages`, `Year` stored as `string` (no numeric validation) · fix: consider `number` type (needs approval)
- [ ] **Nice-to-have** · Events has no structured `Location` field — venue is embedded inline in rich text · fix: add a `Location` field
- [ ] **Nice-to-have** · No truncation on card titles / rating captions — very long values could break layout · fix: apply `textTruncation` on card text
- [ ] **Nice-to-have** *(unverified)* · Lists set `paginationPageSize:4` but `collectionList.pagination` mode is unset; Load More is a manual sibling · fix: confirm Load More is wired to list pagination — *live preview*

## Accessibility & links
- [ ] **Critical** · External links stored without scheme (`www.framer.com`, `www.instagram.com`, `www.linkedin.com`, `www.facebook.com`, `www.x.com`, `www.sannagranqvist.info`) — bare `www.` is treated as an internal path and 404s — "Get template" button + all 5 footer socials · fix: prefix with `https://`
- [ ] **High** · Visible CTA "About book" (Button·Fill) has an empty link (Home) · fix: link to the relevant `/books/:slug`
- [ ] **High** · Visible CTA "Add on Goodreads" has no link set (`/books/:Books` `REMLB26uC`) · fix: add the Goodreads URL (open in new tab) or remove
- [ ] **High** · No current-page (active) state anywhere — Nav Items use hover-underline only, no `link.current.*` defined · fix: add `link.current.textColor`/`textDecoration` to the nav link preset
- [ ] **High** · Error/form message red `rgb(255,34,68)` on white at 14px → 3.77:1, fails WCAG AA body (4.5:1) — Form Button Sm `PeaLp3Op3`, site-wide via footer newsletter · fix: darken to ≥`rgb(200,0,30)` or place on the dark form surface
- [ ] **Nice-to-have** · Hidden leftover empty-link buttons "Pre-oder book" (typo) and "View All" (`visible:false`) on Home · fix: delete; fix the "Pre-oder" → "Pre-order" typo
- [ ] **Nice-to-have** · Stale unused Navigation "Hover" variants contain a leftover "Features" item, a Books→`/` mis-link, and a missing Contact link (live Tap menu is correct) · fix: clean up or fix the Hover variants
- [ ] **Nice-to-have** · External links don't signal they open externally · fix: confirm `link.openInNewTab` + add an external indicator where appropriate
- [ ] *Confirmed OK:* custom `/404` exists, on-brand, "Back home" works; form submit buttons use `htmlTag="button"`; `/#events` anchor target valid. *Not verifiable:* keyboard tab order / focus rings (Framer-managed), live text-over-photo contrast.

---

## Next steps (priority order)

**Critical — fix before publishing**
1. Delete the leftover Kompa "Welcome" and "Bonuses" sections from the homepage (live promo codes / template instructions). → *Content & SEO*
2. Add unique per-page titles + descriptions, and templated meta on both CMS detail pages. → *Content & SEO*
3. Add `https://` scheme to all external/social links. → *Accessibility & links*
4. Replace placeholder Books `Buy Link` (`www.google.com`) with real purchase URLs. → *CMS*

**High — clear defects**
5. Fix `/contact` Message field's wrong input name "Email" (breaks submissions). → *Content & SEO*
6. Replace "© Placeholder" footer copyright. → *Content & SEO*
7. Add Alt fields to Books/Events + bind image alt; add alt to About/Hero images. → *Content & SEO*
8. Fix heading hierarchy (eyebrows → `p`; item Title = H1 on detail pages). → *Content & SEO*
9. Empty-link CTAs "About book" / "Add on Goodreads"; add nav current-page state; darken error red. → *Accessibility & links*
10. CMS: required Image/Buy Link, rename `Latest?`, surface Events `Date`, fill `Language`, fix empty "Register here", add list empty-states. → *CMS*
11. Replace hard-coded white/black colors with tokens; delete 6 duplicate text presets + unused `Link` preset; standardize appear-effect recipes; add Event Card title hover. → *Styles*
12. Normalize section padding ladder (48→32→16) and home vertical rhythm; fix `/about` 0px bottom padding; step tablet padding to 32px. → *Responsive*
13. Rename `Product Card`'s two identical "Variant 1"; fix Event Card's malformed control names; remove 3 unused custom fonts; rename ~89 default layer names. → *Structure*

**Nice-to-have — polish**
14. Remaining items in each area above (token naming, responsive breakpoints on text styles, help text, dead max-widths, trailing spaces, hidden leftover buttons, pauseOffscreen, etc.).

*Analytics install cannot be verified via the agent — check manually.*
