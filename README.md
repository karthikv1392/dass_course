# DASS course website

Jekyll site for Design and Analysis of Software Systems, structured for GitHub Pages.

## Content model

- `_data/course.yml` contains course-wide metadata.
- `_data/navigation.yml` controls the sidebar navigation.
- Root Markdown pages contain the main course sections.
- `_layouts/default.html` and `assets/css/style.scss` define the shared presentation.

## Local development

With Ruby and Bundler installed:

```sh
bundle install
bundle exec jekyll serve
```

Then open `http://localhost:4000/dass_course/`.

## GitHub Pages

Update `url` and `baseurl` in `_config.yml` if the repository name or hosting path changes. Enable GitHub Pages for the repository's publishing branch. The current structure is designed to work as a project site at `/dass_course/`.

