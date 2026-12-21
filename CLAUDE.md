# homelab-selfuryon.github.io

The org's GitHub Pages site: articles about the platform. Card: `meta/homelab-selfuryon.github.io.md`.

- Jekyll without a theme, built in CI by `actions/jekyll-build-pages` (safe mode: only the GitHub
  Pages plugin allowlist). There is no local Jekyll; the PR check is the build.
- Posts in `_posts/`, English. Text wrapped as usual in markdown. Never `{{` or `{%` in a post
  outside `{% raw %}`: Liquid renders posts.
- Everything is public: no hosts, IPs, domains or people beyond the org. No p2p.org internals.
- Diagrams are copies of `meta/diagrams/`; the source of truth stays in `meta`.
- Conventional Commits, signed commits, PRs only (`final-check` is the required check).
