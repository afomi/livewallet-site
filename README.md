## livewallet.app

Jekyll site for livewallet.app, deployed to GitHub Pages by GitHub Actions on push to `main`.

Use Ruby 4.0 and Node.js 20 or newer (CI uses Node.js 22).

```sh
bundle install
npm ci
npm run build   # Build the CSS, then the production site in _site/
```

For local work, run `npm run dev:css` beside `npm run dev`: the first rebuilds the CSS on change, the second serves the site with Jekyll.

Tailwind CSS 4 is compiled by its own CLI (`@tailwindcss/cli`); there is no PostCSS step.
`npm run build:css` reads `_tailwind/main.css` and writes `assets/css/main.css`, which is gitignored and which Jekyll copies unchanged.
Run it before `bundle exec jekyll build`; a build without it has no stylesheet.
Edit `_tailwind/main.css` to configure Tailwind and register template sources.
Its `@source` paths are relative to that file.
Generated output and dependencies are not scanned; add an `@source` entry when adding a new directory of page templates.
Use complete class names in Liquid templates so Tailwind can detect them.

See the [Tailwind 4 upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
for utility changes and supported browsers.

* See the [wiki](https://github.com/afomi/jekyll-with-tailwind-to-s3-via-github-actions/wiki) for instructions
* See https://jekyll.afomi.com/ for the results
