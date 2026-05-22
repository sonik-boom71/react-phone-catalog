# React Phone Catalog

## [DEMO LINK](https://sonik-boom71.github.io/react-phone-catalog/)

---

## About the project

A fully functional **Apple device store** built with React 18 + TypeScript. Browse phones, tablets and accessories — add items to cart or favourites, filter by specs, switch themes and languages.

Inspired by the real Apple Store experience with a clean, modern UI and smooth navigation.

---

## Features

- **Product catalog** — phones, tablets, accessories with sorting, filtering and pagination
- **Search** — debounced live search across products
- **Product details** — image gallery, colour & storage picker, full specs table
- **Shopping cart** — add/remove items, change quantity, persistent via localStorage
- **Favourites** — save products, persisted between sessions
- **Dark mode** — full theme switch, saved to localStorage
- **Language switcher** — EN / UA / RU
- **Responsive** — mobile, tablet and desktop breakpoints
- **HashRouter** — compatible with GitHub Pages

---

## Pages

| Page | Description |
|---|---|
| Home | Banner slider, hot deals, brand new models, shop by category |
| Phones | Full catalog with sort & filter |
| Tablets | Full catalog with sort & filter |
| Accessories | Full catalog with sort & filter |
| Product details | Gallery, colour/storage selector, specs, you may also like |
| Cart | Items list, quantity controls, checkout total |
| Favourites | Saved products |
| Not found | 404 page |

---

## Technologies

- **React 18** + **TypeScript**
- **React Router v6** (HashRouter)
- **Context API** — cart, favourites, theme, language, products
- **SCSS Modules** — component-scoped styles
- **Swiper** — touch-friendly sliders
- **Vite** — fast build and dev server
- **gh-pages** — GitHub Pages deploy

---

## Run locally

```bash
git clone https://github.com/sonik-boom71/react-phone-catalog.git
cd react-phone-catalog
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.
