---
title: "What accessibility overlays are, and why they don't work"
author: 'Pedro Ferreira'
section: 'Comparisons and myths'
tags:
  - screen-readers
  - low-vision
  - assistive-technology
  - accessible-content
  - alt-text
  - accessibility-testing
  - ai
status: published
published: '2026-11-29'
description: 'What accessibility overlays are, their pros and cons, one example from a real website, and how SightPress deals with them.'
slug: why-accessibility-overlays-dont-work
image: /assets/articles/why-accessibility-overlays-dont-work.jpg
image_alt: 'The colonnaded front of the Palais Bourbon in Paris, seen across the Seine. The columns and pediment are a picture printed on a sheet hung over scaffolding, with the words Assemblée nationale across it. Two signs on the sheet say, in French, that the National Assembly is renovating its colonnade and pediment, the heritage of the French people, and that during the works, the session continues. Both show a QR code; one also gives the address www.assemblee-nationale.fr.'
image_caption: 'A picture of a facade, hung over the real one during repairs to the Palais Bourbon in Paris. An overlay also covers what is underneath, but without the repairs.'
image_credit: 'Photo by [Ibex73](https://commons.wikimedia.org/wiki/User:Ibex73) on [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Palais_Bourbon,_seat_of_the_French_National_Assembly_(2).jpg), cropped, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)'
canonical: 'https://sightpress.org/blog/why-accessibility-overlays-dont-work/'
---

# What accessibility overlays are, and why they don't work

By Pedro Ferreira

29 November 2026

You may have seen a small button in the corner of a website, often a figure in a circle, that opens a panel of accessibility settings. It usually belongs to an accessibility overlay. This article explains what overlays are, what they're good and bad at, and how SightPress deals with them.

## What an accessibility overlay is

An accessibility overlay is a script that changes a web page in the visitor's browser to try to make it more accessible. The website's owner usually adds it with one line of code from another company, such as accessiBe, UserWay or AudioEye.

Most overlays do one or both of these things:

- **Offer settings:** bigger text, different colours, highlighted links, or modes for keyboard and screen reader users.
- **Attempt repairs:** guess missing alt text, add labels to buttons and form fields, or change how the keyboard works.

The website underneath stays as it was. The overlay makes its changes again each time a page loads.

## Pros

- **They're quick to add.** Nobody has to change the website's code or content.
- **They cost little to start with.** A yearly subscription can be cheaper than an audit and repairs.
- **They can fix some simple problems.** A script can enlarge text, change colours or make some controls reachable from the keyboard.
- **Some people find them useful.** In [a 2024 study of blind and low-vision web users](https://create.uw.edu/accessibility-overlays-can-make-websites-less-accessible), 7 people said overlays were somewhat effective and 3 said very effective.

## Cons

- **They have to guess.** A script can tell that something is a button, but not always what the button is for. It can describe a photo, but it doesn't know why you chose it.
- **They can add barriers.** Their changes can clash with a visitor's screen reader, keyboard or browser settings.
- **They repeat what visitors already have.** People who need speech or larger text usually have it set up on their own device, for every website. An overlay's settings are one more thing to learn, and they may be different on the next site.
- **They leave the problems in place.** If the script is blocked, fails or is removed, every barrier is still there, and each new page can add more.
- **Many people don't find them useful.** In the same study, 16 people said overlays were not at all effective and 8 said not very. The University of Washington's report says 42 percent of survey respondents stopped using websites that had them.
- **They don't guarantee compliance.** The [European Commission](https://digital-strategy.ec.europa.eu/en/policies/web-accessibility) says overlays that don't ensure the website itself meets the standard "are not an appropriate solution". In the US, the Federal Trade Commission [ordered accessiBe to pay $1 million](https://www.ftc.gov/news-events/news/press-releases/2025/04/ftc-approves-final-order-requiring-accessibe-pay-1-million) over its claims that its tool could make any website compliant.

The pros are mostly about convenience for the website's owner. The cons fall mostly on the people the overlay is meant to help.

## An example: the theatre filters that disappeared

The Bushnell, a performing arts centre, had the accessiBe overlay on its website. Its concert page had a list of filters with checkboxes, so that visitors could narrow down the events.

The accessibility specialist Adrian Roselli [recorded what happened](https://adrianroselli.com/2020/06/accessibe-will-get-you-sued.html) when he turned on the overlay's "Keyboard navigation" setting, crediting Manuel Matuzović with finding the bug:

1. The checkboxes disappeared, leaving blank spaces.
2. Some text turned orange on white, with a contrast of 2 to 1. The minimum for normal text is 4.5 to 1.
3. Turning the setting off reloaded the page and lost every choice already made.

The setting meant for keyboard users made the page harder for them to use. Fixing the page itself would have needed no setting at all: an ordinary checkbox already works with a keyboard and a screen reader.

```html
<label><input type="checkbox" name="type" value="jazz"> Jazz</label>
```

## How SightPress deals with overlays

I'm a blind web developer, and I don't need each website to bring its own imitation of my screen reader. I need a checkbox to be a checkbox. That's the thinking behind [SightPress](https://sightpress.org), a CMS for everyone, designed with blind and low-vision creators and audiences in mind.

- **It doesn't include an overlay.** Accessibility is built into the pages and the admin, so there's nothing to switch on.
- **It doesn't load overlays from other companies.** SightPress pages tell the browser to refuse scripts from other websites, so pasting in an overlay's usual line of code won't work. A developer can still change the code of their own installation.
- **It checks content before it's published.** A missing image description, for example, stops the page from being published until someone writes one or marks the image as decorative.
- **It checks every theme's colours.** A colour that would be too hard to read is refused, and the message says which colours clash.
- **It lets people decide.** If a site turns on the AI assistant, it can suggest alt text, but a page showing that suggestion can't be published until a person has checked it.
- **It's tested as it's built.** Automated accessibility and keyboard tests run on every change, because the place to find a barrier is in the code.

SightPress can't promise that every website made with it will be perfectly accessible. No tool can. What it can do is help people find and fix problems at the source, so that visitors can use the website with the tools they already have.

Follow the development of [SightPress on GitHub](https://github.com/sightpress).
