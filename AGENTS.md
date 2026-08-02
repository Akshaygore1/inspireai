## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## Styling with Tailwind v4

This project uses Tailwind CSS v4 with the `@tailwindcss/vite` plugin (not the deprecated `@astrojs/tailwind` integration).

- Global styles live in `src/styles/global.css`, which imports Tailwind via `@import "tailwindcss";`.
- `global.css` is imported in `src/layouts/Layout.astro` frontmatter; do not move it to `public/`.
- Add custom theme tokens and `@theme` blocks in `global.css` — no `tailwind.config.js` file is used.
- Reference the [Tailwind v4 docs](https://tailwindcss.com/docs) and [Astro styling guide](https://docs.astro.build/en/guides/styling/) when writing styles.
