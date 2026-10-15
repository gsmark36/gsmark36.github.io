# NASA Punk Theme

### [[Demo Page](https://gsmark36.github.io)]

A single-page Jekyll template for academic homepages, based on **Minimal Light** and inspired by **Lone Trail / Starfield / Endfield** art designs. It is built and deployed automatically by [GitHub Pages](https://docs.github.com/en/pages).

### Reference Jekyll themes

- [Minimal Light](https://github.com/yaoyao-liu/minimal-light)
- [Researcher](https://github.com/bk2dcradle/researcher)
- [Cactus](https://github.com/chrismwilliams/astro-theme-cactus)

### Directory

```
├── _data/publications.yml   # Publication list
├── _includes                # Template and sidebar icons
├── _layouts/homepage.html   # Page layout
├── _sass                    # Styles: _layout.scss (layout), _nasa.scss
├── _tools/contours.py       # Contour background generator
├── assets                   # Images, fonts, files and scripts
├── _config.yml              # Site configuration
└── index.md                 # Homepage content
```

### Custom design

- Edit the basic information and links in `_config.yml`. 
- Write the page content in `index.md`. Each `## Heading` becomes its own panel.
- Write news items as `- **2026.10** Event` to get the date style.
- Add publications to `_data/publications.yml` and put their figures in `assets/img/`.
- Change colours and panel opacity in the palette at the top of `_sass/_nasa.scss`.
- Generate a contour background with `python3 _tools/contours.py --seed 42`.

### Local preview

```
jekyll serve
```

Then open <http://localhost:4000>.
