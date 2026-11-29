---
title: Accessibility
description: How accessible this site is, what I know isn't right yet, and how to tell me if something gets in your way.
---

I want this site to work for anyone who lands on it, however they're reading it (screen reader, keyboard, zoomed right in, phone in one hand, whatever). It's a small personal blog, not a big organisation, but that's no excuse for being lazy about it.

## What I'm aiming for

The target is the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) at level AA. I think the site is **partially compliant** at the moment. Most of it meets the standard, and the bits that don't are listed below.

## What should work

- You can get around the whole site with a keyboard, and you should always be able to see where you are.
- Pages use proper headings and landmarks, so screen readers can jump about.
- Text can be zoomed to 200% (and the layout copes down to a 320px wide screen) without anything disappearing off the side.
- Body text has strong contrast against the background.
- Search (the magnifying glass, or ⌘K) opens in a dialog you can close with Escape.
- Images have text alternatives.

## Things I know aren't right yet

I last checked the site on 29 November 2026, using automated testing (axe) and a keyboard run-through. That turned up a few things I'm fixing:

- The highlighted item in the top navigation is pale grey with white text, which isn't enough contrast.
- When you search, a screen reader isn't told how many results came back (or that there were none), and using the arrow keys to move through results isn't announced.
- The link back to the home page is labelled "Nathan Pitman – go to homepage", which doesn't match the greeting you see on screen. That can trip up voice control.
- There's no "skip to content" link yet, so keyboard users have to tab past the navigation on every page.
- The search animation and smooth scrolling ignore your "reduce motion" setting.

## The old stuff

Most of this site is a recovered archive of posts I wrote between 2002 and 2013. I've left the words alone (that's sort of the point), which means the alt text, link wording and the many links that open in a new tab are as I wrote them back then. Some of it won't be great. If an old post is unusable for you, tell me and I'll sort it.

## Other people's content

Comments and likes under posts come from Bluesky and Mastodon, so the words and avatars are other people's. I can't promise they'll have useful descriptions.

## Tell me if something's broken

If you hit a problem, or need something in a different format, drop me a message on [Bluesky](https://bsky.app/profile/nathanpitman.com) or [LinkedIn](https://www.linkedin.com/in/nathanpitman/). Let me know the page and what went wrong, and I'll do my best to fix it (or at least get you what you were after).

This page was written on 29 November 2026 and will be updated whenever I fix one of the issues above.
