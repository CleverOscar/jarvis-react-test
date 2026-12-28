# Jarvis React Test

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-ffd24a?style=for-the-badge&logo=github&logoColor=111111)](https://cleveroscar.github.io/jarvis-react-test/)
[![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=111111)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-7-646cff?style=for-the-badge&logo=vite&logoColor=ffffff)](https://vite.dev/)

A small React + Vite test application built to verify an end-to-end GitHub workflow: repository access, commits, branches, and free hosting on GitHub Pages.

## Live Demo

**[Open the live React test app](https://cleveroscar.github.io/jarvis-react-test/)**

> If your browser redirects to an old custom domain, open the link in a private/incognito window or clear cached site data. The default GitHub Pages URL above is the current live address.

## What This Project Proves

- GitHub account connected and verified
- React starter code pushed to `main`
- Feature/test branch creation verified
- GitHub Pages deployment branch published
- Public live URL available for browser testing

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | React 19 |
| Build tool | Vite 7 |
| Hosting | GitHub Pages |
| Version control | Git + GitHub |

## Project Structure

```text
jarvis-react-test/
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx
    ├── index.css
    └── main.jsx
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/CleverOscar/jarvis-react-test.git
cd jarvis-react-test
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Branches

| Branch | Purpose |
| --- | --- |
| `main` | React + Vite source code |
| `gh-pages` | Published GitHub Pages build |
| `test/jarvis-branch-check` | Branch-creation workflow test |

## Author

**Oscar Pacheco Ortiz**  
GitHub: [@CleverOscar](https://github.com/CleverOscar)

---

Built as a setup test for future React projects — portfolio sites, game pages, dashboards, and full-stack experiments.
