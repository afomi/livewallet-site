# livewallet-site

Jekyll site for livewallet.app, deployed to S3 behind CloudFront by GitHub Actions on push to `main`.
Build with `bundle exec jekyll build`; success is the `done in N seconds` line.

This site promotes the book *Using Bitcoin*, and nothing more of the book lives here.
The book is produced in `~/workspace/bitcoin-book` (LaTeX, `build.sh`) and read and sold at using-bitcoin.com (`~/workspace/using-bitcoin-website`, which holds the web edition, the sales page at `/buy/`, the draft PDFs and the download gate).
This repo holds the homepage promotion, the two cover images, and one redirect: `/bitcoin-book/` to `https://using-bitcoin.com/`.
There is no `/book/` page here; the homepage links straight to using-bitcoin.com.
Changes to the promotion on this homepage happen here; changes to the sales page, the book's content or its web edition happen there.

Ruby is pinned to the minor version (4.0), not an exact patch, in three places that move together: `Gemfile`, `.github/workflows/build-and-deploy.yml` and `README.md`.

## Image sources

The pages reference the `.webp` files in `assets/images/`.
Only the `.webp` files live here; the PNG sources stay upstream in bitcoin-book and are not committed to this repo:

| Served | Source |
|---|---|
| `book-cta.webp` (2432 x 1442, alpha) | `~/workspace/bitcoin-book/images/web/book-cta.png` |
| `book-sketch.webp` (1392 x 2088) | `~/workspace/bitcoin-book/images/web/book-sketch.png` |

Notebook illustrations live in `assets/images/notebooks/`.
PNG sources stay in `~/workspace/livewallet/images/`; only the `.webp` files are committed here.
Names are `<notebook-slug>-{banner,card,og}.webp`.
Generated 2026-09-15: `seed-and-wallet` and `keys-and-addresses`.

The bitcoin-book project regenerates the cover, makes the WebP there, and copies the `.webp` here (see its `PLAN.md` and `COVER_BRIEF_2026_09_13.md`).
To remake a WebP from a PNG:

```sh
cwebp -q 82 -m 6 book-cta.png -o book-cta.webp
```

Alpha is preserved by default.
Keep the `width` and `height` attributes on the `<img>` tags in sync with the file.

## Pages

Give every page a trailing-slash `permalink:` (`/bitcoin-book/`).
The S3 website endpoint serves `bitcoin-book/index.html` at `/bitcoin-book/` but does not map `/bitcoin-book` to `bitcoin-book.html`.
The one exception is `404.html`, which keeps its filename so a CloudFront custom error response can point at `/404.html`.
