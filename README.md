## Deploy Jekyll to S3 using GitHub Actions

Use Ruby 4.0 and Node.js 20 or newer (CI uses Node.js 22).

```sh
bundle install
npm ci
npm run dev   # Serve locally with Jekyll
npm run build # Build the production site in _site/
```

Tailwind CSS 4 runs through `jekyll-postcss` and `@tailwindcss/postcss`.
Production builds use Tailwind's built-in optimization and minification.
Edit `assets/css/main.css` to configure Tailwind and register template sources.
Its `@source` paths are relative to the project root because `jekyll-postcss`
does not pass a stylesheet filename. Generated output and dependencies are not
scanned; add an `@source` entry when adding a new directory of page templates.
Use complete class names in Liquid templates so Tailwind can detect them.

See the [Tailwind 4 upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
for utility changes and supported browsers.

* See the [wiki](https://github.com/afomi/jekyll-with-tailwind-to-s3-via-github-actions/wiki) for instructions
* See https://jekyll.afomi.com/ for the results
