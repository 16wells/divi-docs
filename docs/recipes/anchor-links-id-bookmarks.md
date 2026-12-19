---
title: "Anchor Links (ID Bookmarks) in Divi 5"
description: "Jump visitors to a specific section, row, column, or module on the same page: give the target an ID in Divi 5's Attributes group, then point a link at #that-id."
category: recipes
tags: [recipes, how-to, anchors, links, attributes]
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
4. Set **Attribute value** to your bookmark name.

The ID rules above apply here too.

!!! note "Older CSS IDs after migration"
    If an older CSS ID is missing after migration, re-add it manually in this panel.

## Part 2: Link to the bookmark

**Status:** 🔬 Needs Testing

Use the ID with a leading `#` as the link URL.

1. Select the button, text, image, or other module that should do the jumping.
2. Open **Content → Link**.
3. In **Module Link URL**, enter `#pricing` (your ID, with the `#`).
4. Leave **Module Link Target** on the same window (**In the Same Window**).

### Linking from another page

**Status:** 🔬 Needs Testing

To jump to a bookmark on a different page, use the full path plus the ID, for example `/services/#pricing`.

## Test checklist for 16wells.dev

Part 2 stays labeled 🔬 Needs Testing until every item here has been verified on 16wells.dev.

- [ ] CSS ID on a Section, then link from a Button module
- [ ] CSS ID on a Row and a Module
- [ ] Link from a different page using `/page/#id`
- [ ] Sticky header offset: does the target land under the header?
- [ ] Smooth scrolling behavior
- [ ] Custom Attributes route versus the CSS ID field

## Troubleshooting

!!! warning "The link does nothing"
    Check for a typo between the link and the ID, a duplicate ID elsewhere on the page, or an ID that starts with a number.

!!! warning "The target hides under a sticky header"
    Add `scroll-margin` to the target via CSS (untested).

!!! warning "The ID is missing after migration"
    Re-add it under **Advanced → Attributes**.

## Related

- [Attributes Options](../options-groups/attributes.md): the CSS ID field and Attributes group
- [Custom Attributes](../builder/custom-attributes.md): the **+ Add Attribute** panel and Target dropdown
- [Link Options](../options-groups/link.md): the Module Link URL field
- [How to Add Anchor Links to Specific Sections Inside the Same Page Layout](https://help.elegantthemes.com/en/articles/2679601-how-to-add-anchor-links-to-specific-sections-inside-the-same-page-layout){:target="_blank"}: the official Elegant Themes help article
