# JAZRO Pokémon App

A simple Pokédex built with **Vue 3**, **Pinia**, **Vue Router**, and **Bootstrap 5.3**, consuming the public **PokéAPI**.

# Features
- Fetch 100 Pokémon on load and show them as responsive cards
- Search/filter by name (substring match)
- Click a card to open a details page
- Details page shows types, abilities, stats, height/weight, flavor text, images
- Loaders during network requests
- Pinia state management for list, details cache, and user edits (nicknames + notes)
- Responsive layout with Bootstrap 5

# Tech Stack
- Vue 3 + Vite
- Pinia
- Vue Router
- Boostrap 5.3 (CSS only)

# Getting Started

```bash
# 1) Install dependencies
npm install

# 2) Start dev server
npm run dev
# => open the shown URL (e.g., http://localhost:5173)

# 3) Build for production
npm run build

# 4) Preview production build locally
npm run preview
