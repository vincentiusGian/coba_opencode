---
title: "Building this site with Astro"
description: "A quick walkthrough of how this portfolio and blog was put together with Astro, content collections, and Tailwind."
pubDate: 2026-09-01
tags: ["astro", "tutorial", "webdev"]
---

This site is built with [Astro](https://astro.build), the all-in-one framework for content-driven websites. Here's a quick tour of how it's wired together.

## The stack

- **Astro 7** for routing, rendering, and content
- **Tailwind CSS 4** for styling
- **Content collections** for all blog posts
- **Deployed** as static files anywhere

## Content collections in a nutshell

Blog posts live as plain Markdown files in `src/content/blog/`. A single config file describes the frontmatter contract:

```ts
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import { z } from 'astro/zod';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.coerce.date(),
    tags: z.array(z.string()).default([]),
  }),
});

export const collections = { blog };
```

Every field is validated with Zod, so a typo in a frontmatter key fails the build instead of silently breaking the page.

## Rendering single posts

Each post gets its own URL using a dynamic route:

```astro
---
import { getCollection, render } from 'astro:content';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map((post) => ({
    params: { slug: post.id },
    props: { post },
  }));
}
// ...
const { Content } = await render(Astro.props.post);
---

<Content />
```

Astro turns each Markdown file into a static HTML page at build time. No client-side JavaScript, no runtime, just fast pages.

## Why static?

For a personal site, a static build is hard to beat: it's free to host, near-instant to load, and easy to reason about. If the blog ever grows, Astro can pull in [Webhooks, servers, and hybrid rendering](https://docs.astro.build) without rewriting the site.

That's about it — the whole setup is admirably small. If you're curious, you can adapt this exact pattern for your own site.