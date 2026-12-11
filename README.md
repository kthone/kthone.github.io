# Taehoon Kim — academic homepage

A responsive, dependency-free website for https://kthone.github.io/.

## Edit

- `index.html`: biography, publications, education, links.
- `style.css`: layout, typography, responsive breakpoints.
- `assets/`: portrait and publication images from the previous personal homepage.

## Preview

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

## Deploy

GitHub Pages: deploy from the `main` branch, `/` (root). `.nojekyll` bypasses Jekyll. Pushing changes to `main` updates the site.

## Content sources

- https://sites.google.com/view/taehoonkim0723 (biography, publications, images, education, service, social links)
- Linked arXiv records (paper titles)

Layout inspiration: https://junoh-kang.github.io/ and https://mjmjeong.github.io/. Implementation is original; no template or code copied. Contact uses the author's university email. The CV and TS-CFG preprint were updated and published at the author's request on 11 December 2026.

## Public documents

- `assets/Taehoon_Kim_CV.pdf`: current CV.
- `assets/papers/ts-cfg.pdf`: clean author version of the TS-CFG preprint; no review underlines.
- `assets/ts-cfg.png`: thumbnail from the paper's method figure.

Keep these paths stable when replacing the PDFs so links in shared CVs and messages continue to work.
