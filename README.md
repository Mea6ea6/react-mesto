<div align="center">
  <img src="public/xicon.svg" width="88" alt="Mesto icon">

# Mesto React
**The Mesto photo-card app rewritten in React 18 + Vite.**

[![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)](#tech-stack)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](#tech-stack)
[![React Router](https://img.shields.io/badge/React%20Router-CA4245?style=flat&logo=reactrouter&logoColor=white)](#tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](#tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](#tech-stack)
[![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat&logo=eslint&logoColor=white)](#tech-stack)

</div>

## About
The second stage of the Yandex Practicum "Mesto" course project: the same app as the
[vanilla JS version](https://github.com/Mea6ea6/mesto), rebuilt as React components, with sign-up / sign-in pages and
a protected main page. It talks to the course's shared sandbox API (cards, profile) and its authorization service.
It is a learning project.

## Screenshots
<table>
  <tr>
    <td><img src="docs/screenshots/home-desktop.png" alt="Main page, desktop"></td>
    <td><img src="docs/screenshots/home-mobile.png" width="260" alt="Main page, mobile"></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/edit-profile-desktop.png" alt="Edit profile popup"></td>
    <td><img src="docs/screenshots/image-popup-desktop.png" alt="Image popup"></td>
  </tr>
</table>

<img src="docs/screenshots/login-desktop.png" width="480" alt="Login page">

<sub>Screenshots use invented demo data and generated pictures (the course API was mocked).</sub>

## Features
- Profile: edit name and description, change the avatar.
- Cards: add a card, delete your own cards (confirmation popup), like / unlike, open the photo in an image popup.
- Registration and login pages (`/signup`, `/signin`); the main page `/` is a protected route that redirects when not logged in.
- JWT kept in `localStorage` and checked on load; log out from the header (burger menu on small screens).
- Info tooltip popup with the result of registration.
- Current user shared through React Context (`CurrentUserContext`).
- Native browser form validation on the auth forms.

## Tech stack
- React 18, react-router-dom 6
- Vite 4 with `@vitejs/plugin-react`
- Plain CSS organised in BEM blocks
- ESLint (react, react-hooks, react-refresh plugins)
- gh-pages for deployment

## Project structure
```
public/        # static files (favicon)
src/
  blocks/      # BEM CSS blocks
  components/  # App, Main, Header, Card, popups, Login, Register, ProtectedRoute...
  contexts/    # CurrentUserContext
  images/      # SVG icons and logo
  utils/       # api.js (cards/profile), auth.jsx (register/login/token check)
  vendor/      # normalize.css, fonts, CSS variables
index.html, vite.config.js
```

## Getting started
```bash
npm install
npm run dev       # Vite dev server
npm run build     # production build into dist/
npm run preview   # preview the build
npm run lint
```
Without access to the course API the page loads but shows no data.

## Mesto series
| Repository | Stage |
| --- | --- |
| [mesto](https://github.com/Mea6ea6/mesto) | Vanilla JS (OOP) + Webpack frontend |
| **react-mesto** | Same frontend rewritten in React + Vite (this repo) |
| [express-mesto-gha](https://github.com/Mea6ea6/express-mesto-gha) | Express + MongoDB backend |
| [react-mesto-api-full-gha](https://github.com/Mea6ea6/react-mesto-api-full-gha) | Full-stack monorepo: React frontend + Express backend |

## Notes
Educational project (Yandex Practicum).
