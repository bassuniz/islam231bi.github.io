# Personal site

A small Jekyll site, built and hosted by GitHub Pages. Pushing to `main` publishes it.

## Write a post

Add a Markdown file named `_posts/YYYY-MM-DD-some-title.md`:

```markdown
---
title: Some title
---

The post goes here.
```

It appears in the Blogs tab (`/blog/`) and in the RSS feed at `/feed.xml`.
Posts dated in the future stay hidden until the site is next built after that date.

## Edit the rest

| To change | Edit |
|---|---|
| Bio and contact links | `index.md` |
| Project list | `_data/projects.yml` |
| Name and tabs | `_includes/header.html` |
| Design | `assets/style.css` |

## Preview locally

This needs Docker. The site is then at <http://localhost:4000>.

```sh
docker run --rm -it -p 4000:4000 -v "$PWD":/site:ro -w /usr/local/bundle \
  -e PAGES_REPO_NWO=bassuniz/islam231bi.github.io --entrypoint jekyll \
  ghcr.io/actions/jekyll-build-pages:v1.0.13 \
  serve --source /site --destination /tmp/site --host 0.0.0.0 --baseurl ""
```
