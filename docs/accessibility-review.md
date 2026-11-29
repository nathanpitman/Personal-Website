# Accessibility review — November 2026

A review of nathanpitman.com against **WCAG 2.2 level AA**, carried out on 29 November 2026. It is the source for the known issues listed on the draft accessibility page (`src/content/pages/accessibility.md`). Update both together when an issue is fixed.

## How it was checked

- Built the site (`npm run build`) and served `dist/` locally.
- Ran axe-core 4.10 (WCAG 2.0/2.1/2.2 A and AA rules, plus best-practice rules) on the home page, `/about/`, `/archives/`, `/colophon/`, two posts, a tag page and the 404 page, at 1280px and 375px wide.
- Tabbed through each page to check focus order and that focus is visible.
- Checked reflow at 320px wide (no sideways scrolling found).
- Read the source for things scanners can't see: the search dialog, the mobile menu, motion, alt text and link behaviour.

Not covered: testing with a real screen reader (VoiceOver, NVDA), 200% text zoom across every template, and a manual read of the alt text on all 1,016 archive images. Those are worth doing before the page is called final.

## What already works well

- `lang="en"` on every page, a unique `<title>`, one `<h1>` and sensible heading order.
- Landmarks: labelled `<nav>`, `<main>` and `<aside>` on every template.
- Every icon button (search, menu, close) has an accessible name, and the menu button updates `aria-expanded`.
- Search runs in a native `<dialog>`, so focus is trapped while it's open and Escape closes it.
- Focus is visible on every link and button checked.
- Body text (#222 on white) and secondary text (#555, #767676) all pass 4.5:1.
- No horizontal scrolling at 320px.
- Every image in the built site has an `alt` attribute (30 are empty, which is right if they're decorative).

## Issues found

Ranked by impact. "Fails" means a WCAG 2.2 AA failure; "Advisory" means good practice that isn't strictly required at AA.

**Update, 29 November 2026:** issues 1–8 are fixed in the same branch (see "Fixes made" below). Issue 9 is left as it is on purpose.

| # | Issue | WCAG | Status | Where | Suggested fix |
|---|---|---|---|---|---|
| 1 | Active nav item is white text on `#999999`: **2.84:1** (needs 4.5:1). | 1.4.3 Contrast (Minimum) | Fails | `--active-bg` in `src/styles/main.css`, every page | Darken `--active-bg` to `#767676` (4.54:1) or `#6b6b6b` (5.33:1). |
| 2 | Search results are injected into `#modal-search-results` with no live region, so screen reader users aren't told how many results appeared, or that there were none. | 4.1.3 Status Messages | Fails | `BaseLayout.astro` | Add a visually hidden `role="status"` element and write "8 results" / "No results found" into it. |
| 3 | Arrow-key highlighting of search results uses a `.selected` class only. Screen readers don't hear which result is highlighted. | 4.1.2 Name, Role, Value | Fails (for arrow-key use) | `BaseLayout.astro` | Either move real focus to the result link, or use `role="listbox"`/`option` with `aria-activedescendant`. Moving focus is simpler. |
| 4 | The home link's visible text is "hello, my name is nathan pitman." but its accessible name is "Nathan Pitman – go to homepage". Speech-control users who say what they see may not hit it. | 2.5.3 Label in Name | Fails (low impact) | `BaseLayout.astro` | Drop the `aria-label` and let the visible text be the name, or make the label start with the visible words. |
| 5 | No "Skip to content" link. Landmarks technically meet 2.4.1, but keyboard users still tab through the nav, search and menu on every page. | 2.4.1 Bypass Blocks | Advisory | `BaseLayout.astro` | Add a skip link as the first focusable element, visible on focus, pointing at `<main id="content">`. |
| 6 | No `prefers-reduced-motion` handling: `scroll-behavior: smooth` and the search dialog's scale/fade animation run for everyone. | 2.3.3 Animation from Interactions (AAA) | Advisory | `main.css`, `BaseLayout.astro` | Wrap smooth scrolling in `@media (prefers-reduced-motion: no-preference)` and skip the WAAPI animation when reduce is set. |
| 7 | Current page in the nav is shown with a class only, not `aria-current="page"`. | 1.3.1 Info and Relationships | Advisory | `BaseLayout.astro` | Add `aria-current="page"` to the active nav link. |
| 8 | The search field sets `outline: none`. The caret shows focus, and it's the only control focused when the dialog opens, so it passes, but only just. | 2.4.7 Focus Visible | Advisory | `#modal-search-input` in `main.css` | Add a visible focus style to the search row. |
| 9 | Archive posts (2002–2013) open 486 links in a new tab with no warning, and their alt text was written at the time and hasn't been reviewed. | 3.2.5 (AAA), 1.1.1 | Advisory / unreviewed | Legacy post bodies | Leave the post bodies alone (they're historical), but say so on the accessibility page. Optionally add a visually hidden "(opens in a new tab)" at render time. |

## Third-party content

- **Comments and likes** are pulled from Bluesky and Mastodon. The markup is ours, but the text and avatars come from other people.
- **Google Analytics** loads a script but adds nothing visible.

## Fixes made

1. `--active-bg` is now `#707070` (white on it is 4.95:1).
2. Search has a visually hidden `role="status"` line that reads the result count, or "No results found.". The visible "No results found." is now a separate element, outside the results list.
3. Search uses the ARIA combobox pattern: the field has `role="combobox"`, `aria-expanded` and `aria-activedescendant`, and the results are a `role="listbox"` of `role="option"` links with `aria-selected`. The highlighted result also gets a dark left bar, not just a pale grey background.
4. The home links (nav and sidebar `SiteIdentity`) no longer have an `aria-label`. The avatar has `alt=""`, so the link's name is the greeting you see.
5. A "Skip to content" link is the first thing on every page. It jumps to `#content`, just before the page content.
6. Smooth scrolling only runs under `prefers-reduced-motion: no-preference`. The search dialog and mobile menu skip their animations when "reduce motion" is set.
7. The active nav link has `aria-current="page"`.
8. The search row shows a 2px dark underline while the field has focus.
9. Not changed: archive post bodies are left as written. The accessibility page says so.

The accessibility page is now live at `/accessibility/` (route `src/pages/accessibility.astro`), linked from the footer and listed in `public/llms.txt`.

## Still to do

- A VoiceOver or NVDA pass on the home page, a post and the search dialog.
- Optionally, add a visually hidden "(opens in a new tab)" to `target="_blank"` links at render time, without touching post bodies.
