---
title: 'SightPress 0.7.2: safer defaults from our own security review'
author: 'Pedro Ferreira'
section: Releases
tags:
  - release-notes
  - sign-in-and-security
  - themes
status: published
published: '2026-12-15'
description: 'SightPress 0.7.2 makes a few safer choices found in our own security review. There is nothing to do besides updating.'
slug: sightpress-0-7-2-security-hardening
image: /assets/articles/sightpress-0-7-2-security-hardening.png
image_alt: 'SightPress logo. SightPress 0.7.2 is out! Safer defaults from our own security review.'
canonical: 'https://sightpress.org/blog/sightpress-0-7-2-security-hardening/'
---

# SightPress 0.7.2: safer defaults from our own security review

By Pedro Ferreira

15 December 2026

Before 0.7.0 we went through SightPress looking for security problems. Most of what we found went into 0.7.0. SightPress 0.7.2 (with the skeleton at 0.7.1) brings the rest: small changes that close doors nobody could open yet, so they stay closed later.

## What changed

- **`system:check` warns you about risky settings.** If debug mode is on in production, or the website's secret key is easy to guess (for example one character repeated), you get a warning. It doesn't stop the check, and it never prints the secret.
- **Themes publish only the files SightPress serves.** That's CSS, JavaScript, SVG, PNG, JPEG, WebP, icons and WOFF2 fonts, and never hidden files. The web server that comes with SightPress sends them with the same safety headers as the rest of the website.
- **No fixed keys.** Rate limits and the hashes that keep phone numbers private refuse to work without a key, instead of falling back to a fixed one.
- **The AI assistant knows this release.** Its help answers point to the current documentation.

## How to update

Update the usual way; there's nothing else to run. If `system:check` shows a warning, turn debug mode off or make a new random secret. If one of your themes uses another file type, such as GIF or TTF, convert it. [Update SightPress](https://docs.sightpress.org/latest/how-to/update-sightpress/#072) has the details, and the [0.7.2 release notes](https://github.com/sightpress/core/releases/tag/0.7.2) list every change.
