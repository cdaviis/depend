# Dependable Computing Laboratory

Jekyll site for [Dr. Wenchao Li](https://sites.bu.edu/depend)’s Dependable Computing Laboratory at Boston University.

This copy is not published. GitHub Pages on this personal account is turned off, because the public address would be `cdaviis.github.io`.

Publish from a GitHub account or organization the lab owns, or from a hostname the lab controls. A project site’s address is `https://<owner>.github.io/<repository>/`, and `baseurl` in `_config.yml` has to match that path. The lab organization [BU-DEPEND-Lab](https://github.com/BU-DEPEND-Lab) would serve the site at `bu-depend-lab.github.io`, which is separate from this personal account. A university hostname can be added as a custom domain on that site. The existing lab site is [sites.bu.edu/depend](https://sites.bu.edu/depend).

The Pages workflow in `.github/workflows/pages.yml` is disabled. Turn it on only after the repository lives under the publishing owner.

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

`_config.yml` sets `baseurl: "/depend"`. In templates, site links go through `relative_url` so they keep that prefix.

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

Open http://127.0.0.1:4000/depend/. Jekyll rebuilds when a file is saved. Stop the server with Ctrl-C.
