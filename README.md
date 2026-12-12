# Devin Fisher Portfolio

A personal portfolio website for Devin Fisher. It introduces Devin and brings together his education, professional experience, skills, and contact information. The home page also links to a small Snake game created as an AI collaboration project.

## Run locally

This is a static website; it has no build step, package installation, or backend.

1. Clone or download this repository.
2. Open `index.html` in a browser.

For a local web server, open a terminal in the project directory and run:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>. If the `python` command is unavailable, try `python3 -m http.server 8000`, or use a static server extension such as Live Server in VS Code.

## Pages

- `index.html` — portfolio home page and featured links
- `education.html` — education and relevant coursework
- `experience.html` — professional and project experience
- `skills.html` — technical skills, strengths, and achievements
- `contact.html` — email and social profiles
- `collab_with_AI.html` — accessible Snake game with keyboard and button controls

The repository also contains `about.html`, `post.html`, and `scratch.html`, which are additional/template or scratch pages and are not part of the main navigation.

## Project structure

```text
.
├── assets/       # favicon and template images
├── css/          # site stylesheets
├── images/       # additional images
├── js/           # shared site scripts
└── *.html        # portfolio pages and game
```

The site uses HTML, CSS, and JavaScript. Bootstrap, Google Fonts, Font Awesome, and some page imagery are loaded from external services, so an internet connection may be needed for all visual elements and responsive navigation to appear as intended. The Snake game logic is included directly in `collab_with_AI.html`.

## Updating the site

Edit the relevant HTML page for its content and `css/styles.css` for shared presentation. Keep paths relative to the repository root so the pages work both locally and when hosted as a static site. There is no automated test or build command configured.
