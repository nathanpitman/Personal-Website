---
title: Colophon
description: What this site is actually built with — It's Typography, underlying Framework, Deployment process, Site search mechanics, Tags, Analytics and Accessibility.
---

This website is a pretty discreet pile of code holding together a couple of decades of personal ramblings and nonsense (2003 to date with a decade plus gap from 2014 to 2026). Here's how it's all put together.

## Typography Choices

Headings are set to use your system default Sans Serif font (San Francisco on Mac and Segoe UI on Windows), body text meanwhile is set in Lora (falling back to Georgia or you next available serif option).

## Site Framework

The site itself is built with [Astro](https://astro.build). Every post is a simple Markdown file with a bit of YAML at the top (title, date, tags etc) which Astro turns into plain static HTML at build time. There's no database and no server doing anything clever. I'm not using any fancy pants CSS framework, just good old plain vanilla CSS.

## Website Deployment

The site is hosted on [GitHub Pages](https://pages.github.com), deployed by a GitHub Action every time I push (or overnight, in case I've dated a post ahead of time and its date has arrived). During deployment any inline images over 800px get scaled automatically using [Sharp](https://www.npmjs.com/package/sharp). Once deployment it done, I ping [IndexNow](https://indexnow.org) so new posts turn up more quickly on search surfaces than they would otherwise.

## Site Search

[Pagefind](https://pagefind.app) handles on site search (that's the little magnifying glass, or ⌘K), creating an index at deploy time which can be queried using the Pagefind JavaScript search API.

## Post Tags

The site is architected around a corpus of new and historical post tags, I regularly review tags to make sure I don't end up with meaningless groupings with only a handful of posts. While I've not touched the body content of historical posts, I have audited and consolidated historical tags.

## Analytics

There's a Google Analytics tag in the header at the moment, though I'd like to switch this out for something less intrusive when I have time.

## LLM Site Summary

There's a machine-readable site summary at [/llms.txt](/llms.txt) following the emerging [llms.txt standard](https://llmstxt.org/), for AI systems that crawl or index the site.

## Accessibility

I'd love for this site to work for anyone who lands on it. This might just be a small personal blog, but that's no excuse for being lazy about accessibility.

I target [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) at level AA. The site is **reasonably compliant**. The templates (navigation, search, page layouts) should meet the standard, but some very old archive posts probably won't.

I've run automated testing (axe) and a manual run-through with a keyboard. I haven't done a proper pass with a screen reader though.

If you hit a problem, or need something in a different format, just drop me an email at <a href="#" class="contact-email" data-user="hello" data-domain="nathanpitman.com">hello [at] nathanpitman.com</a>.

This page was last updated on the 29th of November 2026. I'll update it again whenever something changes.
