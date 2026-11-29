# Akhil Gandhi — Personal Website

Source for my personal site: **https://akhilgandhi1999.github.io/Personal-Website/**

Site Reliability Engineer. The site covers my experience, projects, expertise (practices, certifications, toolbox) and résumé, styled as a terminal in a GitHub Dark / Light theme.

[LinkedIn](https://www.linkedin.com/in/ak-gandhi/)

## Tech stack

- [SvelteKit 2](https://kit.svelte.dev/) + Svelte 4, TypeScript, Vite 5
- `@sveltejs/adapter-static`: every page is prerendered to plain HTML
- SCSS + Tailwind; fonts are Inter and JetBrains Mono
- Hosted on GitHub Pages and deployed by GitHub Actions

## Run it locally

Needs Node 20 and Yarn 1.

```bash
yarn install
yarn dev          # dev server at http://localhost:5173
yarn build        # static site into build/
yarn preview      # serve the build at http://localhost:4173/Personal-Website
yarn check        # type and accessibility checks (svelte-check)
```

## Where the content lives

All the text is in plain TypeScript files, so updating the site rarely means touching a component.

| What | File |
| --- | --- |
| Home (headline, roles, pills, links, tool carousel) | `src/lib/params.ts` |
| Experience | `src/lib/experiences.params.ts` |
| Projects | `src/lib/projects.params.ts` |
| Education | `src/lib/education.params.ts` |
| Expertise (practices, certifications, toolbox, tool pages) | `src/lib/expertise.ts` |
| Page titles, descriptions, structured data | `src/lib/seo.ts` |
| Theme colours | `src/lib/index.scss` |
| Résumé PDF | `static/Akhil_Gandhi_Resume.pdf` |
| Logos and images | `static/` |

`scripts/make-og-image.py` and `scripts/make-favicon.py` regenerate the link-preview image and the favicon.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes `build/` to the `gh-pages` branch. GitHub Pages serves that branch. A deploy takes about a minute, and Pages can cache old files for up to 10 minutes afterwards.

The site is served from `/Personal-Website`, which is set in `svelte.config.js` as `paths.base`. Keep `paths.relative: false` there: without it, share images, canonical links and the sitemap get broken relative URLs.

## Credits

Built on the [slick-portfolio-svelte](https://github.com/RiadhAdrani/slick-portfolio-svelte) template by Riadh Adrani, heavily customised.
