---
title: "Anchor Links (ID Bookmarks) in Divi 5"
description: "Jump visitors to a specific section, row, column, or module on the same page: give the target an ID in Divi 5's Attributes group, then point a link at #that-id."
category: recipes
tags: [recipes, anchor-links, id, bookmarks, attributes, custom-attributes, link]
related: [attributes, custom-attributes, link]
divi_version: "5.x"
last_updated: 2026-12-19
---

# Anchor Links (ID Bookmarks) in Divi 5

How to jump visitors to a specific section, row, column, or module on the same page using an ID bookmark.

## Overview

An ID bookmark jumps visitors to a specific section, row, column, or module on the same page. It works in two parts:

1. **Part 1** gives the target element an ID.
2. **Part 2** points a link at `#that-id`.

!!! warning "Documentation status"
    Part 1 is documented in the [Attributes Options](../options-groups/attributes.md) and [Custom Attributes](../builder/custom-attributes.md) pages. Part 2 is 🔬 Needs Testing on 16wells.dev. The [Link Options](../options-groups/link.md) page says the **Module Link URL** field accepts anchor links but gives no steps.

## Part 1: Set the ID

**Status:** ✅ Documented

1. Open the settings of the section, row, column, or module you want visitors to land on.
2. Go to **Advanced → Attributes**.
3. Enter the bookmark name in the **CSS ID** field, for example `pricing`.

### ID rules

- **Unique on the page.** Two elements with the same ID break the bookmark.
- **Cannot start with a number.**
- **No spaces or special characters** such as `@`, `#`, or `&`.
- **Keep it lowercase and hyphenated** (for example `pricing-table`, not `Pricing Table`).

!!! note "Do not type the # here"
    The `#` belongs to the link in Part 2. The ID itself is just `pricing`.

### Alternative: the Custom Attributes route

**Status:** ✅ Documented

The same result is available from the unified Custom Attributes panel:

1. Open the element's settings and go to **Advanced → Attributes → + Add Attribute**.
2. Set **Target** to the right DOM node. Some modules render several nodes, so pick the one you want visitors to land on.
3. Set **Attribute name** to `id`.
4. Set **Attribute value** to the bookmark name, for example `pricing`.

The ID rules above apply here too.

## Part 2: Point a link at the ID

**Status:** 🔬 Needs Testing on 16wells.dev

What the existing docs support:

- The **Module Link URL** field accepts anchor links ([Link Options](../options-groups/link.md)). To jump to the element from Part 1, the value would be `#pricing`.

What is not yet documented or confirmed:

- The exact steps and menu path for each link location (module link, button, text link, menu item).
- Scroll behavior and any offset from sticky headers.

Once this has been tested on 16wells.dev, replace this section with verified steps and change the status to ✅ Documented.

## Related

- [Attributes Options](../options-groups/attributes.md): the CSS ID field and Attributes group
- [Custom Attributes](../builder/custom-attributes.md): the **+ Add Attribute** panel and Target dropdown
- [Link Options](../options-groups/link.md): the Module Link URL field
- [How to Add Anchor Links to Specific Sections Inside the Same Page Layout](../modules/how-to-add-anchor-links-to-specific-sections-inside-the-same-page-layout.md): Elegant Themes help article, imported as a stub
