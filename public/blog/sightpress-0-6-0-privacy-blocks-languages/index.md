---
title: 'SightPress 0.6.0: privacy, new blocks and six languages'
author: 'Pedro Ferreira'
section: Releases
tags:
  - release-notes
  - project-progress
  - accounts-and-membership
  - block-editor
  - accessible-content
  - multilingual
  - admin-panel
status: published
published: '2026-12-05'
description: 'SightPress 0.6.0 adds privacy tools, a Privacy Policy written from your settings, thirteen new blocks and French, German and Italian.'
slug: sightpress-0-6-0-privacy-blocks-languages
image: /assets/articles/sightpress-0-6-0-privacy-blocks-languages.png
image_alt: 'SightPress logo. SightPress 0.6 is out! Privacy, new blocks and six languages.'
canonical: 'https://sightpress.org/blog/sightpress-0-6-0-privacy-blocks-languages/'
---

# SightPress 0.6.0: privacy, new blocks and six languages

By Pedro Ferreira

5 December 2026

SightPress 0.6.0 is out. This release is about the people behind your website and the people who read it: their personal data, the blocks you build pages with, and the languages they use. Nothing on your pages changes until you choose to use the new features.

## What's new

### Your data, in your hands

Everyone with an account can now go to **My account** and see, in plain language, what the website keeps about them. From there they can:

- **download their data**, as a file with an accessible web page that opens without an internet connection, and the same data for computers;
- **delete their account**. The account stops working at once and is erased after a waiting time, seven days unless your organisation changes it. Signing in during that time cancels the deletion.

Pages someone wrote stay on the website, signed by "Former user". If an older backup is ever restored, one command deletes again every account that was deleted since.

Admins have the same tools for answering a request someone sends them by email or by post.

### Personal data is deleted when it is no longer needed

SightPress now deletes old personal data by itself once a day: old audit log entries, accounts that were never confirmed, old invitations and codes, and the record of text messages sent. Under **Site settings**, **Privacy**, admins choose how long each kind is kept, within limits your organisation sets.

### A Privacy Policy written from what your website keeps

SightPress now writes a Privacy Policy from the features that are on, how long each kind of data is kept, and the companies that receive data, such as the text message provider. Turn analytics off, or change how long something is kept, and the dashboard says that the policy needs a review. SightPress never changes your published page by itself: it offers the new text, and you compare it and decide. There is also a record of processing, as a table and a spreadsheet.

### No cookies for visitors who only read

Visitors who only read your website get no cookie, including on pages with a contact form. Nothing loads from other companies unless the reader asks for it, as with videos and maps from other sites. Forms that ask for personal data now say what it is for, with a link to the Privacy Policy, and SightPress keeps a record of what people agreed to.

### Thirteen new blocks

- **Table**, for data such as opening hours and prices, with a caption and headings that screen readers announce from cell to cell.
- **Questions and answers**, which search engines recognise as frequently asked questions, and **Accordion**, for details few people need.
- **Code**, for code examples in up to ten languages, with tabs and a copy button that says when the code is copied.
- **Hero**, a large opening for a page, which can be its title.
- **Quote**, **List**, **Callout**, **Divider** and **Space**.
- **Buttons in a row**, with at most one main button, and **Contact details** and **Links to social networks**, which fill themselves in from the site settings.

Text can now also show **details** such as your phone number or address. Write them once in the site settings, choose **Insert detail** in the editor, and every page follows when they change.

### French, German and Italian, and your own region

The admin panel now speaks French, German and Italian as well as English, Portuguese and Spanish, and each person chooses their region: American or Australian English, Brazilian Portuguese, Mexican or Argentine Spanish, Canadian French, Swiss German, and more. Fluent speakers reviewed every language and region.

Dates, times and numbers follow the language: the page's language on your website, and each person's own language in the admin panel and in their emails. Prices always show their own currency, whatever the language.

A website in one language now shows nothing about languages: no language list on its pages and no translation screens. Add a second language and it all comes back, with any translations you had.

### Sign-ins shared between servers

Sign-ins are now kept in each website's database, so a busy website can run on several web servers and people stay signed in whichever one answers. Redis is supported too. Everyone is signed out once when you update.

## What it isn't yet

SightPress is still an early release for trying out and testing, and running it on a public server isn't covered yet. The privacy tools help you meet data protection law, but they aren't legal advice, and an independent review by someone with data protection experience is planned before version 1.0. Text messages and cloud storage have so far been tested with simulated providers.

## Try it

The [SightPress documentation](https://docs.sightpress.org/) has new guides to downloading your data, deleting your account, answering a data request, choosing how long data is kept, reviewing your Privacy Policy, adding a table, questions and answers or a code example, inserting site details, choosing your language and region, and running a website in one language. The [0.6.0 release notes](https://github.com/sightpress/core/releases/tag/0.6.0) list every change.

If you speak French, German or Italian, or you look after a website's privacy, I'd love to hear how this release works for you.
