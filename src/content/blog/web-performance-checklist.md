---
title: "A tiny web performance checklist"
description: "The ten things I check on every site before calling the performance work done."
pubDate: 2026-08-18
tags: ["performance", "webdev"]
---

Performance work doesn't have to be a science project. Most sites win by getting the fundamentals right and then stopping. Here's the short checklist I run through before I call anything "fast."

## The checklist

1. **Compress images.** Serve WebP/AVIF, set explicit `width` and `height`, and stop shipping 2 MB hero photos.
2. **Self-host fonts, subset them, and use `display: swap`.** Don't block rendering on a font file from another continent.
3. **Only load what's above the fold.** Lazy-load images and iframes that are below the viewport.
4. **Slim the JavaScript.** If a page can be server-rendered, let it be. Add interactivity in small islands, not one giant bundle.
5. **Bundle and minify CSS.** Unused styles are free to cut with a modern CSS toolchain.
6. **Prefetch carefully.** Preconnect to origins you'll actually hit; don't guess.
7. **Cache aggressively with `Cache-Control`.** Fingerprint your filenames so cache-busting is automatic.
8. **Measure on a mid-range phone, not your MacBook.** Real users aren't on fiber.
9. **Audit with Lighthouse, but don't worship the score.** A green 100 on an empty page means nothing.
10. **Test `LCP` first.** Largest Contentful Paint is the biggest lever for perceived speed on real visitors.

## The honest part

Half of these are one-line fixes that take minutes. The other half are *decision* work — choosing fewer dependencies, fewer images, less everything.

Performance is a feature. If the site feels fast, users trust it more, and they'll come back. That's usually the whole game.