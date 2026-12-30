# giovannifereoli.github.io

Source of [giovannifereoli.github.io](https://giovannifereoli.github.io), the academic website of
Giovanni Fereoli. It is built with [Jekyll](https://jekyllrb.com/) and the
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/) theme, and GitHub Pages
publishes it from the `main` branch.

## Updating content

Most updates only touch a YAML file in `_data/`:

| To change | Edit |
| --- | --- |
| News on the home page | `_data/news.yml` (newest first; the home page shows 8) |
| Publications (all pages) | `_data/publications.yml` |
| Awards (home and CV) | `_data/awards.yml` |
| Software cards and repository lists | `_data/software.yml` |
| Recommended resources | `_data/resources.yml` |
| Top navigation | `_data/navigation.yml` |

A publication with `research: /research/ch` appears automatically under "Related Publications"
on that page, and one with `selected: true` appears on the home page. The home-page paper counts
are computed from the same file. The field reference is at the top of `_data/publications.yml`.

Other content:

- **Research projects:** one Markdown file per project in `_research/`.
- **Software pages:** `_software/` (`scb.html` is the Scarabaeus page).
- **Blog posts:** `_posts/YYYY-MM-DD-title.md`.
- **Pages** (Publications, Software, CV, Blog, Resources): `_pages/`.
- **Home page:** `index.html`.
- **CV PDF:** `assets/Giovanni_Fereoli_CV.pdf`, compiled from the CV repository.

Equations: pages in `_research/` and `_software/` load MathJax 3. Write inline math as
`$$...$$` inside a paragraph and display math as a `$$...$$` block; set `mathjax: false` in the
front matter of a page without equations.

## Layout

```text
_config.yml          site settings
_data/               content lists (see above)
_includes/           shared snippets: publication cards, related publications, awards,
                     head/scripts overrides of the theme
_pages/ _posts/      pages and blog posts
_research/ _software/  collections
assets/css/custom.css  site theme on top of Minimal Mistakes (dark and light modes)
assets/js/site.js      color-mode toggle, publication filters, scroll reveal, copy buttons
assets/img/          images used by the pages
assets/resources/    files linked from the Resources page
```

## Local development

Install Ruby 3.x and Bundler, then:

```bash
bundle config set --local path vendor/bundle   # keep gems inside the project
bundle install
bundle exec jekyll serve
```

The site is then at `http://localhost:4000`. The Gemfile uses the `github-pages` gem, so the
local build matches the one on GitHub Pages. The theme is downloaded at build time, so the
first build needs a network connection.
