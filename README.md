# Dependable Computing Laboratory

Jekyll site for [Dr. Wenchao Li](https://sites.bu.edu/depend)’s Dependable Computing Laboratory at Boston University.

Netlify builds this repository with `bundle exec jekyll build` and publishes `_site`. The public address is the Netlify site name, not `cdaviis.github.io`. GitHub Pages on this account stays off.

## Structure

Pages are HTML files in the project root. Shared chrome lives in `_layouts/default.html`, `_includes/header.html`, and `_includes/footer.html`. Styles are `assets/css/style.scss`. Page copy that changes often is in `_data/`, and the HTML pages render those files.

| Path | What it is |
| --- | --- |
| `index.html` | Homepage text |
| `_data/funders.yml` | Homepage funding logos |
| `_data/people.yml` | People page |
| `_data/highlights.yml` | Selected publications, with the original blurbs |
| `_data/bibliography.json` | Numbered publication list and theses |
| `software.html` | Software page |
| `_data/teaching.yml` | Courses. Syllabi are in `assets/docs/` |
| `_data/pictures.yml` | Photo captions. Images are in `assets/images/pictures/` |
| `search.json` | Search index, built from the pages and `_data/` files |

`baseurl` in `_config.yml` is empty because the Netlify site is served from the root of its address. Templates still pass links through `relative_url`.

## Update content

Add a current student in `_data/people.yml` under `students`:

```yaml
- name: Ada Lovelace
  image: /assets/images/people/ada.jpg
  role: Ph.D. Student of ECE (Fall 2026 – )
  interests: Formal Methods
  email: ada@bu.edu
  site: https://example.com
```

Add a selected paper at the top of `_data/highlights.yml`, and add the same paper to `entries` in `_data/bibliography.json` so it appears in the numbered list:

```yaml
- venue: ICML 2027
  title: "Paper title"
  authors: Ada Lovelace and Wenchao Li
  summary: The blurb from the paper announcement.
  links:
    - label: Code
      url: https://github.com/BU-DEPEND-Lab/example
```

Add a course to `_data/teaching.yml`:

```yaml
- code: ENG EC545
  title: Cyber-Physical Systems
  terms: Fall 2026
  level: Graduate course on embedded and cyber-physical systems.
  summary: >
    Course description.
  syllabus: /assets/docs/ec545-syllabus.pdf
```

Add a photo by putting the image in `assets/images/pictures/` and an entry at the top of `_data/pictures.yml`. `caption` is optional.

```yaml
- image: /assets/images/pictures/group-2026.jpg
  title: Group — Summer 2026
  caption: "From left to right: …"
```

The homepage paragraph is the text in `index.html`. Funding logos are `_data/funders.yml` plus files in `assets/images/funders/`. The software page is the paragraph in `software.html`.

## Local preview

Ruby 3 and Bundler are required.

```bash
bundle install
bundle exec jekyll serve
```

Open http://127.0.0.1:4000/. Jekyll rebuilds when a file is saved. Stop the server with Ctrl-C.
