---
title: 'SightPress 0.7.0: write pages your way, fast and checked for security'
author: 'Pedro Ferreira'
section: Releases
tags:
  - release-notes
  - project-progress
  - block-editor
  - publishing-workflow
  - sign-in-and-security
  - accessible-content
  - screen-readers
status: published
published: '2026-12-13'
description: 'SightPress 0.7.0 lets you write a page in Markdown, HTML or plain text, makes every page fast without any setup, and comes after a full security review.'
slug: sightpress-0-7-0-page-editors-speed-security
image: /assets/articles/sightpress-0-7-0-page-editors-speed-security.png
image_alt: 'SightPress logo. SightPress 0.7 is out! Write pages your way, fast and checked for security.'
canonical: 'https://sightpress.org/blog/sightpress-0-7-0-page-editors-speed-security/'
---

# SightPress 0.7.0: write pages your way, fast and checked for security

By Pedro Ferreira

13 December 2026

SightPress 0.7.0 is out. This release changes three things. You can write a whole page as one document. Your website is fast without anyone having to tune it. And every part of SightPress has been checked for security, with checks that keep running. Your pages stay as they are when you update.

## What's new

### Write a whole page as one document

Blocks are a good way to build a page, but moving from block to block isn't always the quickest way to write. With a screen reader, it can mean a lot of navigation. Now you can open any page as one piece of text, in one of three editors:

- **Markdown**, for people who already write that way;
- **HTML**, for people who know it or who paste from another tool;
- **Text only**, plain text with no formatting at all, for a quick correction.

You see the whole page in one text box, headings, tables and all. Saving turns it back into blocks, so the block view, revisions and everything else work as before. Markers in the text show where each block starts, and screen readers read them aloud. If your change would remove or replace blocks, SightPress tells you what will happen and asks you to confirm once before it saves. You can also paste a document with no markers at all: it becomes new blocks.

Text only can't keep bold text or links, and SightPress warns you before you use it on a page that has them. Admins can turn each editor on or off under **Site settings**.

### Fast pages, with nothing to set up

SightPress now keeps each public page ready after its first visit, so the next visitors get it straight away. When you publish or change anything, from a page to the site name or a menu, the pages that show it are made again at once. You never need to clear a cache, though **Site settings → Performance** lets you if you want to.

There's more:

- pictures are sent at the right size for each screen, and the ones further down a page load only when the reader gets near them;
- search stays quick on a website with ten thousand pages;
- the admin's **Pages** list shows one level at a time, so it stays quick however big your website grows.

Every build of SightPress is now measured. If a change makes a page slower, or makes it ask the database too many questions, the build fails before the change can reach you.

Pages for signed-in people are never kept, and visitors who only read still get no cookie.

### Checked for security, area by area

Before version 1.0, I reviewed every part of SightPress for security: sign-in and accounts, who can do what, content and uploads, themes and modules, the AI assistant, text messages, the privacy tools, and what the person who runs the server sees. Each area has a written review note. Two problems in 0.6.0 were fixed in the patch releases 0.6.1 and 0.6.2 before this release, and their security advisories are published:

- changing the phone number on an account didn't always ask for the extra check that other important changes ask for;
- some unusual ways of writing an internet address could get past the check that keeps the AI assistant away from private networks.

New security checks also run on every change from now on. They look for packages with known security problems, follow untrusted input through the code, fuzz the page editors and uploads with odd input, and try to guess passwords. After a few wrong passwords or codes, SightPress now asks the person to wait a few minutes, on every server at once. Error messages and logs no longer contain names, email addresses or phone numbers.

If you find a security problem, please [report it privately](https://docs.sightpress.org/latest/how-to/report-a-security-problem/). That page says how.

## What it isn't yet

SightPress is still an early release for trying out and testing. The security review was done by me, with automated checks, and not by an outside company. Before version 1.0 there will be a guide to running SightPress on a public server. Until then, [What operators must do](https://docs.sightpress.org/latest/security/operators/) lists what whoever runs the server has to take care of. Text messages and cloud storage have so far been tested with simulated providers.

## Try it

The [SightPress documentation](https://docs.sightpress.org/) has new guides to editing a page as [Markdown](https://docs.sightpress.org/latest/how-to/edit-a-page-as-markdown/), [HTML](https://docs.sightpress.org/latest/how-to/edit-a-page-as-html/) or [text only](https://docs.sightpress.org/latest/how-to/edit-a-page-as-text/), turning page editors on or off, keeping your website fast and secure, and clearing the page cache. If you already run 0.6, [Update SightPress](https://docs.sightpress.org/latest/how-to/update-sightpress/) says what changes. The [0.7.0 release notes](https://github.com/sightpress/core/releases/tag/0.7.0) list every change.

If you write in Markdown or HTML with a screen reader, I'd love to hear how the new editors work for you.
