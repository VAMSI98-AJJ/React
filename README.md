# The Copper Spoon 🥄

A restaurant management frontend built for the React Training final assignment. It's a full
bistro website — menu browsing with search/filter/sort, table reservations with validation,
a live "chef's inspiration" pulled from a public API, and more.

## Tech stack

- React 18 + Vite
- React Router DOM v6 (routing, nested routing, dynamic routing, search params)
- Plain CSS with custom properties (no framework — see `src/index.css`)
- [TheMealDB](https://www.themealdb.com/api.php) public API for the "Chef's Inspiration" section

## Getting started

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

To build for production:

```bash
npm run build
npm run preview   # optional: preview the production build locally
```

## Project structure

```
src/
  data/menuData.js            static menu data (categories + dishes)
  context/FavoritesContext.jsx  favorites feature (useReducer + useContext + localStorage)
  hooks/useFetch.js           reusable data-fetching hook (loading/error/refetch)
  components/
    layout/                   Navbar, Footer, Layout (Outlet wrapper), ScrollToTop
    ui/                       FormInput, Loader, SectionHeading — shared building blocks
    menu/                     MenuCard, MenuGrid (search + sort)
  pages/
    Home.jsx, About.jsx, Reservations.jsx, Gallery.jsx, Contact.jsx, NotFound.jsx
    menu/                     MenuLayout (nested parent), MenuAll, MenuCategory, MenuItemDetails
```

## Where each assignment requirement lives

- **5+ pages & routing** — Home, About, Menu, Reservations, Gallery, Contact (`src/App.jsx`)
- **Nested routing** — `/menu` is the parent route; `/menu/starters`, `/menu/main-course`, etc.
  render inside its `<Outlet />` (`src/pages/menu/MenuLayout.jsx`)
- **Dynamic routing (`useParams`)** — `/menu/:categorySlug` and `/menu/item/:itemId`
  (`MenuCategory.jsx`, `MenuItemDetails.jsx`)
- **`useSearchParams`** — menu search + sort, reflected in the URL as `?search=...&sort=...`
  (`src/components/menu/MenuGrid.jsx`)
- **API integration** — `useFetch` hook calls TheMealDB's random-meal endpoint on the Home page,
  with loading, error, and retry states (`src/pages/Home.jsx`)
- **Forms & validation** — Reservation form (name/email/phone/date/time/guest-count validation)
  and a Contact form, both built on a shared `FormInput` component
- **Hooks** — `useState`, `useEffect`, `useRef` (Navbar outside-click detection), `useContext` +
  `useReducer` (favorites), `useId` (accessible form labels), plus custom hooks `useFetch` and
  `useFavorites`
- **Favorites** — heart icon on any dish, persisted to `localStorage`, count shown in the navbar

## Deploying to Netlify

A `netlify.toml` is already included with the build command, publish directory, and the SPA
redirect rule React Router needs (without it, refreshing any page other than `/` would 404).

**Option A — Git-based (recommended):**
1. Push this project to a GitHub repo.
2. On [netlify.com](https://netlify.com), click **Add new site → Import an existing project**.
3. Pick your repo. Build command and publish directory are already set via `netlify.toml`.
4. Deploy — Netlify gives you a live URL.

**Option B — Drag and drop (fastest, no Git needed):**
1. Run `npm run build` locally — this creates a `dist/` folder.
2. Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the `dist/` folder in.
3. You'll get a live URL immediately.

Submit that Netlify URL per the assignment instructions.

## Notes

- Currency is shown in USD ($) — change the `price` values or add a formatter in
  `src/data/menuData.js` if you'd prefer another currency.
- Gallery photos use [Lorem Picsum](https://picsum.photos) placeholders; swap in real photos by
  replacing the `src` URLs in `src/pages/Gallery.jsx`.
- No ESLint config is included to keep the project minimal — feel free to add one.
