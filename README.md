# RecipeFinder

A responsive recipe discovery web app built with React, Vite, Tailwind CSS, and React Router, powered by the [DummyJSON Recipes API](https://dummyjson.com/docs/recipes).

![RecipeFinder Showcase](./recipefinder.jpg)

## Features

- **Browse Recipes** — Paginated recipe grid displaying cuisine, difficulty, rating, and total prep + cook time.
- **Search** — Search recipes by keyword via the DummyJSON search endpoint.
- **Recipe Details** — Dedicated `/recipe/:id` view with full recipe imagery, cuisine, difficulty, rating, review count, and prep/cook times.
- **404 Handling** — Fallback route for unknown paths.

## Tech Stack

- [React 19](https://react.dev/)
- [Vite](https://vite.dev/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- [React Router](https://reactrouter.com/)
- [Axios](https://axios-http.com/)

## Getting Started

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Build production bundle into `dist/` |
| `npm run lint` | Run ESLint across the project |
| `npm run preview` | Preview the production build locally |

## Project Structure

```text
src/
├── components/
│   ├── Navbar.jsx
│   └── RecipeCard.jsx
├── pages/
│   ├── Home.jsx
│   ├── RecipeDetail.jsx
│   └── NotFound.jsx
├── App.jsx
├── index.css
└── main.jsx
```
