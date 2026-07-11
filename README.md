# react-practice-template

A Vite + React starter wired for fast "faux full-stack" practice. Router pre-installed, json-server pre-configured, SCSS with a warm neutral palette.

Built from [Alex Baulderstone's react-scss-template](https://github.com/abaulderstone/react-scss-template) and adapted to fit my personal workflow and learning style. I'll keep tweaking it as I figure out what makes me fastest.

## Stack

- **React 19** + **React Router 8** — SPA with client-side routing
- **SCSS** — variables, mixins, breakpoints, normalize reset
- **json-server** — fake REST API for CRUD practice
- **Vite 8** — fast dev server and bundler

## Quick start

```bash
npm install
cd server && npm install && cd ..
```

**Terminal 1** — Vite dev server

```bash
npm run dev
```

**Terminal 2** — Fake API

```bash
cd server && npm start
```

Vite runs on `localhost:5173`, json-server on `localhost:3000`.

## Palettes

| Color       | Hex       | Role                    |
| ----------- | --------- | ----------------------- |
| Mine Shaft  | `#2D2D2D` | Text, headings          |
| Akaroa      | `#D7C9AE` | Borders, subtle accents |
| Barkey Corn | `#A68763` | Primary accent          |
| White Rock  | `#EAE0D2` | Background              |

## Project structure

```
src/
├── pages/          ← route-level components
├── components/     ← reusable UI pieces
├── services/       ← fetch wrappers (talks to json-server)
├── data/           ← static JSON (countries, etc.)
├── scss/
│   ├── variables/  ← CSS custom properties, palette
│   └── mixins/     ← media queries, flex, grid, theme
└── App.jsx         ← BrowserRouter + Routes
server/
├── db.json         ← your fake database
└── package.json    ← json-server dependency
```

## Why this exists

I learn best by building in quick cycles — form → route → service → display. This template skips the boilerplate so I can get straight to the reps.
