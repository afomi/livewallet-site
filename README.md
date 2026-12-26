## livewallet.app

Jekyll site for livewallet.app, deployed to GitHub Pages by GitHub Actions on push to `main`.

Use Ruby 4.0.
Tailwind is the one shared copy on the machine, not a project dependency: `brew install tailwindcss`.

```sh
bundle install
bin/css                                          # Build assets/css/main.css
JEKYLL_ENV=production bundle exec jekyll build   # Build the production site in _site/
```

For local work, run `bin/css --watch` beside `bundle exec jekyll serve`: the first rebuilds the CSS on change, the second serves the site.

`bin/css` reads `_tailwind/main.css` and writes `assets/css/main.css`, which is committed and which Jekyll copies unchanged.
The deploy never runs Tailwind or npm, so run `bin/css` after changing a template or `_tailwind/main.css`, and commit `main.css` with that change.
A class added to a page without a rebuild has no styles on the live site.
A pre-commit hook guards this: it runs `bin/css` and stops the commit when `main.css` differs from what is staged.
Turn it on once per clone with `git config core.hooksPath .githooks`.
Edit `_tailwind/main.css` to configure Tailwind and register template sources.
Its `@source` paths are relative to that file.
Generated output and dependencies are not scanned; add an `@source` entry when adding a new directory of page templates or a new Markdown page in the root.
Use complete class names in Liquid templates so Tailwind can detect them.

See the [Tailwind 4 upgrade guide](https://tailwindcss.com/docs/upgrade-guide)
for utility changes and supported browsers.

* See the [wiki](https://github.com/afomi/jekyll-with-tailwind-to-s3-via-github-actions/wiki) for instructions
* See https://jekyll.afomi.com/ for the results
