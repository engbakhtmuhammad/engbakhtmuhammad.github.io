# engbakhtmuhammad.github.io

Portfolio of Bakht Muhammad, Flutter developer: https://engbakhtmuhammad.github.io/

Static HTML and CSS, no build step. To preview: `python3 -m http.server 8000`.

- Add a project: copy an `<article class="card ...">` block in `index.html` and put a WebP image (about 720px wide) in `assets/img/`.
- Convert an image: `cwebp -q 80 -resize 720 0 input.png -o assets/img/name.webp`
- After editing, update `lastmod` in `sitemap.xml`.
