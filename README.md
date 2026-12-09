# Molecular Modelling & Engineering group website

The MME group website at [mme-ucl.github.io](https://mme-ucl.github.io), built with Jekyll and the Moonwalk theme.

## Preview locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open the local address printed by Jekyll. To check a production build:

```sh
JEKYLL_ENV=production bundle exec jekyll build
```

## Editing content

- Research pages, `people.md`, `about.md`, `contact.md` and `PhDtheses.md` contain the page text.
- `_data/home.yml` controls navigation, research cards and software links.
- `_layouts/page.html` is the shared layout for group pages. `_sass/moonwalk.scss` and `_sass/list.scss` contain the styles.
- Images and video are stored in `images/`. Use local asset paths with Jekyll's `relative_url` filter.
- Theme demonstration posts and setup documents are retained in the repository but excluded from the published site.

See [content review notes](docs/content-review.md) for sources and the remaining information to confirm.
