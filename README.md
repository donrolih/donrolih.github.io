# donrolih.com

Source of my personal academic website, **[donrolih.com](https://donrolih.com)**: about, publications and CV.

Built with [Jekyll](https://jekyllrb.com/) and served by GitHub Pages from the `main` branch.

## Contents

- `index.md` — About page
- `publications/` — publication list and PDFs
- `_cv/` — LaTeX source of the CV, built to `resume.pdf`
- `_layouts/`, `_sass/`, `css/` — page layout and styles

## Local preview

```sh
bundle install
bundle exec jekyll serve      # http://localhost:4000
```

## Rebuilding the CV

```sh
cd _cv && latexmk -pdf cv.tex && cp cv.pdf ../resume.pdf
```

## Credits

The design is based on the [Researcher](https://github.com/ankitsultana/researcher) Jekyll theme by Ankit Sultana, licensed under the [GNU GPL v3](LICENSE). The CV uses the [moderncv](https://ctan.org/pkg/moderncv) LaTeX class.
