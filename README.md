# Hampus Malmberg — academic website

Personal website built with [al-folio v1.2](https://github.com/alshedivat/al-folio/releases/tag/v1.2) and Jekyll. The live site is published at https://hammal.github.io.

## Run locally

Install Ruby and Bundler, then run:

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000. The dependency versions are recorded in `Gemfile.lock`.

The saved site from before the migration is in `.local-preview/current/` on the machine where the migration was made. It is ignored by Git. To view it alongside the new site, run `ruby -run -e httpd .local-preview/current -p 4002 -b 127.0.0.1` and open http://127.0.0.1:4002. This requires the Ruby `webrick` gem.

## Updating content

- `_pages/about.md`: profile and research interests.
- `_bibliography/papers.bib`: publications; years are grouped automatically.
- `_data/coauthors.yml`: coauthor names and profile links. Use lowercase, accent-free surname keys.
- `_data/socials.yml`: contact and social links.
- `_news/`: announcements.
- `_pages/talks.md` and `_data/talks.yml`: talks.
- `_config.yml`: site settings.

Changes pushed to the default branch are built and published by GitHub Actions.
