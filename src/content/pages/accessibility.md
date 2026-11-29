---
title: Accessibility
description: How accessible this site is, what I've tested, what I know works, and how to tell me if something looks off.
---

I'd love for this site to work for anyone who lands on it, however they're reading it (screen reader, keyboard, zoomed right in, phone in one hand, whatever). This might just be a small personal blog, but that's no excuse for being lazy about accessibility.

## What I'm aiming for

The target is the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) at level AA. I think the site is **partially compliant** at the moment. The templates (navigation, search, page layouts) should meet it, but some very old archive posts probably don't.

## What should work

- You can get around the whole site with a keyboard, and you should always be able to see where you are.
- Pages use proper headings and landmarks, so screen readers can jump about.
- Text can be zoomed to 200% (and the layout copes down to a 320px wide screen) without anything disappearing off the side.
- Body text has strong contrast against the background.
- There's a "skip to content" link at the top of every page (press Tab once to see it).
- Search (the magnifying glass, or ⌘K) opens in a dialog you can close with Escape. Screen readers are told how many results came back, and which one is highlighted as you arrow through them.
- If you've turned on "reduce motion" on your device, the site stops animating.
- Images have text alternatives.

## How I checked

I've run automated testing (axe) and a manual run-through with just a keyboard. I haven't done a proper pass with a screen reader.

## Tell me if something's broken

If you hit a problem, or need something in a different format, drop me an email at <a href="#" class="contact-email" data-user="hello" data-domain="nathanpitman.com">hello [at] nathanpitman.com</a>. Let me know the page and what went wrong, and I'll do my best to fix it (or at least get you what you were after).

This page was last updated on the 29th of November 2026. I'll update it again whenever something changes.
