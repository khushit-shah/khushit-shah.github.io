# Portfolio refresh

Khushit Shah's personal website. Astro builds the static output; GitHub Actions deploys `release` to GitHub Pages. The existing workflow and Pages domain settings are unchanged.

## Develop

```sh
npm ci
npm run dev
npm run build
```

GitHub Pages publishes from the existing Actions workflow, not from a checked-in `dist/` directory. The build uses the custom domain for canonical URLs, RSS and the sitemap.

## Update the résumé

Edit the original LaTeX source at `data/resume.tex`, then build and copy the PDF:

```sh
tectonic -o data data/resume.tex
cp data/resume.pdf public/resume.pdf
pdftotext -layout public/resume.pdf data/resume.txt
```

## Writing

See [how to draft and publish a note](docs/writing.md).

## Content

- `src/pages/index.astro`: homepage and selected work.
- `src/content/blog/`: technical notes. Demo posts are retained as drafts.
- `src/content/work/` and `src/content/projects/`: experience and project details.
- `src/styles/portfolio.css`: portfolio styling, responsive layout and theme.
