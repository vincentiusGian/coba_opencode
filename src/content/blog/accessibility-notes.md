---
title: "Notes on accessibility I wish I'd learned earlier"
description: "A few small habits that made the biggest difference for the people using the things I build."
pubDate: 2026-07-30
updatedDate: 2026-08-05
tags: ["accessibility", "webdev"]
---

Accessibility is easy to treat as a chore until you realize it's mostly *good structure* wearing a different name. Here are the notes I'd hand to myself a few years ago.

## Start with the HTML

Almost every accessibility problem is a semantic problem. A `<button>` for a button, a `<nav>` for navigation, a `<label>` connected to its input. Doing this first fixes most of the rest for free.

```html
<!-- instead of a div with an onClick -->
<button type="button">Open menu</button>
```

## Focus is a feature

Keyboard users need to see where they are. Never remove `outline` without replacing it with something visible. The default focus ring is ugly, sure — make it prettier, but never absent.

```css
:focus-visible {
  outline: 3px solid #4f46e5;
  outline-offset: 2px;
}
```

## Write for contrast

Text needs to be legible, not just *visible*. A quick mental rule: if a color looks "subtle and elegant" on your design mockup, it's probably too faint in real use. Aim for at least WCAG AA (4.5:1) on body text and stop guessing.

## Alt text is content

Write alt text like you're describing the image to someone over the phone. Meaningless or decorative images get `alt=""`. Screenshots get short captions describing what matters about them.

## Test with a screen reader (just once)

`VoiceOver` on macOS or `NVDA` on Windows takes ten minutes to learn the basics. The first time you navigate a page blind, you'll immediately hear all the places where your structure breaks down. It's the fastest education you can get.

None of this requires special talent — it requires treating the user sitting in front of the screen as the standard, not an afterthought.