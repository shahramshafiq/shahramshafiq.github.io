<div align="center">

# The Shahram File

My portfolio, built as a detective's evidence board. Live at [shahramshafiq.me](https://shahramshafiq.me).

![HTML](https://img.shields.io/badge/HTML-single%20file-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-no%20framework-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Hosting](https://img.shields.io/badge/GitHub-Pages-181717?style=flat-square&logo=github&logoColor=white)

</div>

## Overview

I did not want another page with a hero section and three cards, so I made my portfolio a case file. You scroll through an evidence room door and land on a corkboard where my experience, projects and education are pinned up and tied together with red string. This repository is what actually serves the site.

## Key Features

- The door opens as you scroll. There is a skip button if you are in a hurry.
- On a desktop you can drag the cards around and the string follows them.
- Every card opens a short dossier, and works from the keyboard too.
- A UV lamp toggle reveals notes written in invisible ink.
- A contact form (the "tip line"), and a viewer for my resume and certificates.
- On narrow screens the board turns into a simple list, and reduced-motion settings are respected.

## Tech Stack

| Area | What I used |
|---|---|
| Page | One `index.html` with plain HTML, CSS and JavaScript |
| Strings | Inline SVG, redrawn while you drag |
| Fonts | Special Elite and Caveat from Google Fonts |
| Contact form | Web3Forms |
| Hosting | GitHub Pages with a custom domain |

## Project Structure

```text
index.html                       the whole site
CNAME                            points GitHub Pages at shahramshafiq.me
img.png                          the photo on the polaroid
resume.pdf                       opened in the built-in viewer
pmw-certificate.pdf              opened in the built-in viewer
octathorn-completion-letter.pdf  opened in the built-in viewer
```

## Getting Started

There is nothing to install or build.

```bash
git clone https://github.com/shahramshafiq/shahramshafiq.github.io.git
cd shahramshafiq.github.io
python -m http.server 8000
```

Then open `http://localhost:8000`. To change what is on the board, edit the `items` and `links` arrays in `index.html`.

## Author

**Shahram Shafiq** - [GitHub](https://github.com/shahramshafiq) | [LinkedIn](https://www.linkedin.com/in/shahramshafiq/)
