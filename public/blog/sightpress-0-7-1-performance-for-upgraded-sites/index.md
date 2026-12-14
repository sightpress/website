---
title: 'SightPress 0.7.1: admins of updated websites can open Performance'
author: 'Pedro Ferreira'
section: Releases
tags:
  - release-notes
  - admin-panel
status: published
published: '2026-12-14'
description: "SightPress 0.7.1 fixes one problem: on websites made before 0.7.0, admins couldn't open the new Performance settings."
slug: sightpress-0-7-1-performance-for-upgraded-sites
image: /assets/articles/sightpress-0-7-1-performance-for-upgraded-sites.png
image_alt: 'SightPress logo. SightPress 0.7.1 is out! Admins of updated websites can open Performance.'
canonical: 'https://sightpress.org/blog/sightpress-0-7-1-performance-for-upgraded-sites/'
---

# SightPress 0.7.1: admins of updated websites can open Performance

By Pedro Ferreira

14 December 2026

SightPress 0.7.1 fixes one problem from 0.7.0. If your website was made with an older version and you updated it to 0.7.0, its admins couldn't open **Site settings → Performance**. They got a "not allowed" page, and the link wasn't in the menu. Websites made with 0.7.0 weren't affected.

## What went wrong

0.7.0 added a new permission for the Performance settings. New websites gave it to the admin role straight away. Websites that already existed only got new permissions when a module was turned on, so their admins never got this one.

## What changed

The command that updates each website's database after an update, `site:migrate`, now also gives each website the permissions a new version adds. It does this even when there are no tables to update, and it says which permissions it added. If an admin took a permission away from a role, it stays away. Running the command again changes nothing.

This also covers future versions: when a release adds a permission, updated websites get it too.

## How to update

Update to 0.7.1 the usual way, then run `bin/sightpress site:migrate --all` again, even if you already ran it for 0.7.0. [Update SightPress](https://docs.sightpress.org/latest/how-to/update-sightpress/#071) has the steps, and the [0.7.1 release notes](https://github.com/sightpress/core/releases/tag/0.7.1) list the change.
