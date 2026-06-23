# Framer Audit Prompts

Report-first audit prompts for the Framer agent. Each inspects and lists issues with locations before touching anything. Add "then fix the ones I confirm" to action a list, or "report only" to keep it read-only.

Tips: run one area at a time (better than all at once); ask for output "as a table grouped by page" for scannable results.

**Agent can't fully check these** — expect partial/manual results: analytics install (no API), true image file weight in bytes (only display dimensions are readable), keyboard tab order & focus internals, localization/custom headers/rewrites. The agent also **cannot delete pages** (you remove those in the editor) and treats all deletes as confirm-first.

## Styles & tokens

1. **Color styles** — "Audit all Color Styles project-wide. Check naming for a consistent convention, flag vague or duplicate/near-identical names, find elements using hard-coded hex values instead of a linked Color Style, and review folder/group organisation. List any unused styles. Output a table: style name, where used, issue, suggested fix."

2. **Text styles** — "Do the same for Text Styles: naming consistency, folder organisation, text using manual overrides instead of a linked style, duplicate styles that could be merged, and unused styles. Confirm responsive sizes are set per breakpoint where expected. Table: style, usage, issue, recommendation."

## Components

3. **Components** — "Audit all Components and variants. Review names for clarity (flag defaults like 'Component 1'), find near-duplicates that could be merged, spot repeated layouts built manually instead of reusing a component, and flag detached instances. List unused components. Output: component, instance count, issue, recommendation."

4. **Variants & states** — "Review component variant names and structure. Flag unclear variant names, inconsistent naming across similar components, and missing common states (default/hover/active/disabled) where expected. Report by component."

5. **Component properties** — "Check component properties/controls. Flag unclear property names, missing controls that force manual instance edits, and overrides that should be exposed as properties. List by component."

## Layout & spacing

6. **Spacing — Desktop** — "Review spacing consistency on the Desktop breakpoint project-wide: section padding, stack gaps, margins. Flag arbitrary values off the spacing scale (e.g. 23px, 47px), inconsistent section padding across similar pages, and cramped or excessive whitespace. Report by page/section with current value → suggested scale value."

7. **Spacing — Tablet** — "Same spacing review for Tablet. Also flag spacing not adjusted down from desktop, content touching screen edges, and broken alignment. Report by page/section."

8. **Spacing — Phone** — "Same spacing review for Phone. Focus on edge padding (content touching the screen edge), oversized desktop spacing carried down, tap-target sizing, and vertical rhythm between stacked sections. Report by page/section with suggested values."

9. **Responsive breakage** — "Check every breakpoint for responsive issues: horizontal overflow/scroll, fixed-width elements that don't fit phone width, overlapping elements, text overflowing containers, and images stretching or cropping badly. List each by page, breakpoint, and element."

10. **Alignment & containers** — "Audit alignment and layout structure. Flag off-grid/misaligned elements, inconsistent container max-widths across pages, and stacks that should share consistent alignment/distribution. Report by page."

11. **Pins & positioning** — "Find elements using absolute positioning or pins that could break responsively, and flag fixed/pinned elements that may overlap content on smaller breakpoints. List by page and breakpoint."

## Interactions & motion

12. **Appear effects** — "Review Appear (scroll/entrance) effects project-wide for cohesion. Check similar elements share animation type, duration, easing, and delay; flag sections or key elements with no appear effect where neighbours have one; and call out inconsistencies (one section fades, another slides). List by page/section with current setting and a suggested standard."

13. **Hover effects** — "Find interactive elements missing hover states — buttons, links, nav items, cards, CMS list items — across all breakpoints, and flag inconsistent hovers vs similar elements. Note where a tap/active state is needed on mobile. Report grouped by page with element location and suggested treatment."

14. **Transitions & loops** — "Review transitions and any looping/scroll animations for consistency. Flag mismatched transition timing/easing between similar interactions, janky or overly long animations, and loops that may hurt performance. Report by page."

## Content & SEO

15. **SEO metadata** — "Audit SEO for every page and CMS template. Check each has a unique, descriptive Title and Meta Description within sensible lengths; flag missing/duplicate titles or descriptions, missing Open Graph image, and unclear slugs. Confirm CMS detail pages generate meta from collection fields. Table: page, title, description, OG image, issues."

16. **Alt text** — "Find all images/graphics missing alt text project-wide, including images inside components and CMS-bound images. Flag decorative images that should be marked as such, and meaningful images with empty or unhelpful alt. For CMS images, confirm alt is bound to a field. List by page/collection with location and a suggested alt."

17. **Title balance** — "Check that text-wrap Balance is enabled on all titles/headings project-wide for cleaner line breaks. Flag headings where it's off, and long body paragraphs where balance is wrongly applied. List each heading by page with its current setting."

18. **Heading hierarchy** — "Audit heading structure (H1–H6) on every page. Flag pages with no H1 or multiple H1s, skipped levels (H2→H4), and text styled as a heading but set to the wrong tag. Report the current outline per page with fixes."

19. **Proofread** — "Proofread all visible text for spelling, grammar, and consistency (tone, capitalisation, terminology, button-label style). Flag leftover placeholder text (Lorem ipsum, 'Title here'), inconsistent terms, and punctuation errors. List by page with suggested corrections."

20. **Link & CTA copy** — "Review link and button copy. Flag vague labels ('Click here', 'Read more') lacking context, inconsistent CTA wording for the same action, and external links that don't signal they open externally. Report by page."

## CMS

21. **Collection structure** — "Audit all CMS Collections. Review collection and field names for clarity and consistency, check fields have helpful help text where needed, review field order for logical editing, and flag missing slugs, unused fields, or fields that should be required. Output by collection: field, type, help text present, issue, recommendation."

22. **Content completeness** — "Check CMS content completeness across all collections. Flag items missing required fields (image, excerpt, date, SEO), empty/placeholder values, draft items possibly left unpublished, and broken references between collections. List by collection and item."

23. **CMS empty & edge states** — "Check CMS-driven lists for empty and edge cases. Flag lists with no empty-state design, items with very long/short text that break card layouts, and missing fallback images. Report by collection and where it surfaces on the site."

## Accessibility

24. **Contrast** — "Run a colour-contrast check against WCAG AA. Flag text and interactive elements failing AA (4.5:1 body, 3:1 large text), including text over images and hover states. List by page with the colours, ratio, and a suggested fix."

25. **Keyboard & focus** — "Audit keyboard accessibility, focusing on what's structurally checkable: links/buttons built from non-interactive layers (plain frames/text with no link or button tag), interactive elements not using a semantic tag (button/a), and controls that rely on hover alone with no tap/active equivalent. Note that Framer manages tab order and default focus rings automatically, so flag only structural issues. Report by page."

## Housekeeping

26. **Layer names** — "Audit layer names across all pages and components. Flag default/auto names (Frame, Stack, Text, Group 1), inconsistent naming, and deeply nested unnamed groups that make the tree hard to navigate. Report grouped by page/component with current → suggested name."

27. **Hidden elements** — "Find all hidden elements project-wide (hidden layers, elements hidden per breakpoint, zero-opacity or off-canvas items). For each, note whether it looks intentional (responsive variant) or leftover clutter to delete. List by page and breakpoint."

28. **Welcome note** — "Check the canvas for a welcome/orientation note. If none exists, suggest adding a sticky note covering project structure, naming conventions, and where key sections live, so collaborators can orient quickly. If one exists, check it's current. Also flag any stray/outdated notes."

29. **Unused cleanup** — "Find everything unused and safe to clean up: unused Color Styles, Text Styles, Components, and CMS fields; empty pages/stacks; orphaned off-canvas frames; duplicate assets. List each with location and confirm it's unused before suggesting deletion."

30. **Canvas organisation** — "Review how pages and frames are arranged on the canvas. Flag overlapping/messy layout, pages not grouped logically, and missing section labels. Suggest a tidier arrangement."

## Links & navigation

31. **Broken links** — "Check every link in the project. Flag broken/empty links, links to non-existent pages, external links not set to open in a new tab, and anchor links whose target section doesn't exist. List by page with the link element and destination."

32. **Nav & footer consistency** — "Audit the navigation and footer across all pages and breakpoints. Flag inconsistent menu items between pages, links missing from the mobile menu, missing current-page states, and footer links that 404. Report by breakpoint."

33. **404 & system pages** — "Confirm a custom 404 page exists, is on-brand, and has a clear way back to the homepage. Flag if missing or default, and check any redirects are still valid."

## Performance & assets

34. **Images** — "Audit images/assets for performance using what's inspectable: flag images whose source is much larger than their display size, decorative/background media that's unusually heavy, and large background videos or autoplaying media. (Framer auto-optimises formats and lazy-loads, so skip those.) List by page with the asset and a suggested optimisation."

35. **Fonts** — "Review fonts in use. Flag the total number of families and weights loaded, weights used only once or near-identical ones that could be cut, and missing fallbacks. Suggest a leaner set."

36. **Embeds & code** — "List all code components and embeds. Flag any that could hurt performance or break (third-party scripts, iframes) and note where they're used."

## Forms

37. **Forms** — "Audit all forms. Check each has clear labels/placeholders, validation, an error state, a success/confirmation state, and is actually connected to a destination (email/webhook/CMS). Flag missing required fields and inaccessible inputs. List by page and form."

## Pre-launch

38. **Cross-breakpoint consistency** — "Compare each page across Desktop, Tablet, and Phone. Flag content present on one breakpoint but missing on another, different ordering, spacing not adapted, and elements that look unfinished on a breakpoint. Report by page and breakpoint."

39. **Pre-publish sweep** — "Run a pre-publish QA sweep and give me a prioritised pass/fail checklist: SEO title/description complete per page, site favicon and default social share image set (site metadata), custom 404, all links working, forms connected, no placeholder content, no leftover hidden elements, responsive across all breakpoints, alt text present. Flag analytics separately as a manual check (can't verify via the agent). List what to fix."
