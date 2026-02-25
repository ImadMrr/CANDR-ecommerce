# AGENTS.md

## Cursor Cloud specific instructions

This is a React 18 single-page e-commerce app (Create React App) located in `skyjo/`. There is no backend, database, or Docker setup. Product data is fetched from the public API `https://dummyjson.com/products`.

### Running the app

- **Dev server:** `cd skyjo && npm start` (serves on `http://localhost:3000`)
- **Build:** `cd skyjo && npm run build`
- **Tests:** `cd skyjo && CI=true npm test -- --passWithNoTests` (no test files currently exist)
- **Lint:** `cd skyjo && npx eslint src/` (expects 0 errors; warnings are pre-existing)

### Notes

- The app requires internet access to fetch product data from `https://dummyjson.com/products`. Without it, the home and catalogue pages will show no products.
- Cart and favorites state is stored in browser `localStorage` (no server-side persistence).
- ESLint config is embedded in `skyjo/package.json` under `eslintConfig` (extends `react-app` and `react-app/jest`).
