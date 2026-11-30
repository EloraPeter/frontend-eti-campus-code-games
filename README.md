# ETI Campus Code Games — Frontend

Static browser frontend for the ETI Campus Code Games platform. It includes the learner-facing pages and an admin area, with stylesheets and JavaScript kept in separate folders.

## Preview
Serve the repository root with a static file server and open `pages/index.html`. The frontend connects to a separately maintained API; configure its base URL in the relevant JavaScript/config files before using it with a backend.

## Project layout
- `pages/` — home, competition, dashboard, and admin screens
- `css/` — page styling
- `js/` — browser-side logic
- `assets/` — images and other static files

This repository contains no package manifest or build step; it is served as static files.