# homelab-selfuryon.github.io

Articles about the [homelab-selfuryon](https://github.com/homelab-selfuryon) platform, published at
<https://homelab-selfuryon.github.io>.

The site is plain Jekyll with the plugins GitHub Pages allows (`jekyll-feed`, `jekyll-seo-tag`,
`jekyll-sitemap`) and no theme: `_layouts/`, `assets/style.css`. The `Pages` workflow builds it on
every pull request with `actions/jekyll-build-pages`, checks the internal links of the output, and
deploys it from `main`.

- A post is `_posts/YYYY-MM-DD-<slug>.md`, served at `/posts/<slug>/`. Front matter: `title`,
  `description` (also the link preview), `image` (the preview picture), optionally `reading`.
- Pictures go to `assets/img/`. The diagrams in `assets/img/diagrams/` are copies of
  [`meta/diagrams`](https://github.com/homelab-selfuryon/meta/tree/main/diagrams): change them
  there and copy them over, light and dark together.
- Facts in an article must match `meta` and the repositories at the time of writing; link to the
  decision rather than retelling it in full.
