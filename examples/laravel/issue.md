**Suggested effort:** low

## Context

On signed-in pages, pulling past the top or bottom of the page (the bounce Safari draws on Mac and iPhone) shows white. The header and footer are both a dark brand color, so the white reads as a gap.

## What should happen

* Scrolling past the top of a signed-in page shows the dark brand color above the header.
* Scrolling past the bottom shows it below the footer.
* The page itself looks exactly as it does now: white content area, same header and footer.

## Constraints

* Signed-in pages only: everything on `layouts/app`. Public pages are unchanged.
* Use the existing dark color from the theme config. No new color, no hex values in views.
* Don't disable or change the bounce itself (no `overscroll-behavior` changes).

## Done when

1. On a signed-in page, the background shown past the edges is the dark color; the content area is still white.
2. Every signed-in page is visually unchanged at rest.
3. Public pages are unchanged.
4. A feature test pins (1) and (3), so a later layout change can't quietly undo it.

## How to check

* Quick (every round): on one signed-in page and one public page, check the computed background of the root and body elements. Headless Chrome doesn't bounce, so check the color rather than trying to overscroll.
* Final: the full test suite, PHPStan and `npm run build`; compare a few signed-in pages before and after at desktop and phone width.

## Design rule

`docs/design/design-language.md`, Signed-in pages → Layout.

+++ Agent notes

* `resources/views/layouts/app.blade.php` puts a white background on `<body>` and nothing on `<html>`.
* Browsers paint the overscroll area from the root or body background; check which one Safari actually uses before choosing where the dark color goes.

+++
