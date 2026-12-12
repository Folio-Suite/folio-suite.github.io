<!-- SPDX-FileCopyrightText: 2026 the Folio Project -->
<!-- SPDX-License-Identifier: MIT -->

# Folio Suite website redirects

The [Folio Suite website](https://foliosuite.dev/) is maintained in
[www-folio](https://github.com/Folio-Suite/www-folio). Please make website
changes and report issues there.

This repository keeps old `folio-suite.github.io` links working. GitHub Pages
serves these static files from the root of `main`. Keep Pages enabled and
leave the custom domain on `www-folio`.

- [Home](https://folio-suite.github.io/) forwards to [foliosuite.dev](https://foliosuite.dev/).
- `/UndoKit/` and `/UndoKit/latest/` forward to the [current guide](https://foliosuite.dev/documentation/undokit/).
- The [0.2.0 release](https://github.com/Folio-Suite/UndoKit/releases/tag/0.2.0)
  links to `/UndoKit/versions/0.2.0/`. Its [destination on foliosuite.dev](https://foliosuite.dev/UndoKit/versions/0.2.0/)
  currently opens the latest guide. The original 0.2.0 documentation is no longer hosted.

The landing pages use immediate HTML redirects with a visible link as a fallback.
JavaScript preserves query strings and fragments. For old UndoKit topic bookmarks,
`404.html` tries the same topic in the current guide. Unrelated paths stay on the error page.

The repository is archived to keep these redirects stable. Unarchive it before
changing a redirect, then verify the deployed links before archiving it again.
