# ATN DAC landing page

This is a small Jekyll site for GitHub Pages. The landing page content is in
`index.md`; the shared page structure is in `_layouts/default.html`.

## Preview locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve --baseurl "" --livereload
```

Open <http://localhost:4000>. Jekyll rebuilds the page when files change.

The `baseurl` is set to `/atn-dac` for the GitHub project-site preview. When
the `atn.ioos.us` custom domain is configured, change `baseurl` in
`_config.yml` to an empty string.
