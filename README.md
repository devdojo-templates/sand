# Sand

<img src="./thumbnail.png" style="width:100%; height:auto" />

The Sand template for DevDojo.

A dead-simple personal site for someone who writes and ships: off-white paper, one warm clay accent, a sand watercolour fading in at the edges, and a small preview card that follows your pointer down the writing and project lists.

Five pages: Home, Writing, Projects, About and Now.

It is written in the HTML syntax of
[DevDojo Framework](https://github.com/thedevdojo/framework).

## What is in it

```
public/              served as it is: images, js, favicon.png, favicon.svg, robots.txt
src/
  pages/             one file for each page
    project/[project.slug].html     one page for each entry of project
    writing/[writing.slug].html     one page for each entry of writing
  components/
    layouts/main.html              the page frame: head, nav, footer
    sections/                      the sections pages are made of
    footer.html, nav.html          parts every page shares
  data/
    site.json                      the site's name, navigation and settings
    collections/*.json             experience, now, project, tools, writing
  css/site.css       the theme: colours, type and motion
  design.md          the design notes
template.json        how DevDojo lists the template
thumbnail.png        the picture DevDojo shows for it
```

A section is a file in `src/components/sections/`. It names what it takes in
`<Props />`, and the `.yml` beside it says how DevDojo's editor shows those
fields.

## Running it

With the `devdojo` command from DevDojo Framework:

```bash
devdojo serve
```

serves the site at `http://localhost:8000` and reloads the page as you edit.

```bash
devdojo lint .
```

checks every page and prints anything that does not compile.
