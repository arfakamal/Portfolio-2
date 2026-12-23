# Arfa K — Personal Portfolio

A responsive, accessible personal portfolio built with plain HTML, CSS and vanilla JavaScript.

## Project structure

All project files are in the root directory. There are no nested asset folders.

```text
portfolio/
├── index.html
├── style.css
├── main.js
├── profile-photo.png
├── resume.pdf
└── README.md
```

## Run locally

Open `index.html` in a browser, or run a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Resume

The resume actions link to `./resume.pdf` and download the included PDF.

## Notes

- Content is based on the supplied resume.
- The supplied portrait is stored as `profile-photo.png` in the project root.
- The visual direction adapts the supplied portfolio template's dark, futuristic aesthetic, cyan accents and centered hero portrait into a lightweight static site.
- Google Fonts are loaded from Google Fonts when online; system fallbacks are provided.
