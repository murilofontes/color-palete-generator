# CLAUDE.md — Color Palette Generator

This file provides guidance for AI assistants working on this codebase.

## Project Overview

A React-based color palette generator that allows users to create, organize, and delete named color swatches. Built with Create React App (CRA) using React 17 class-based components.

## Tech Stack

| Layer | Technology |
|---|---|
| UI Library | React 17.0.2 |
| Build Tooling | Create React App (react-scripts 4.0.3) |
| Styling | Plain CSS (component-scoped) |
| Testing | Jest + @testing-library/react |
| Package Manager | npm or yarn |

## Project Structure

```
src/
├── index.js                    # React entry point (renders <App />, imports global CSS)
├── App.js                      # Root class component — owns all state and core logic
├── App.test.js                 # Smoke test for App component
├── setupTests.js               # Jest/testing-library setup
├── assets/
│   ├── images/
│   │   └── icon-delete.svg    # Delete icon used in CardColor
│   └── stylesheets/
│       ├── index.css           # Global styles and layout
│       ├── normalize.css       # Browser normalization
│       └── reset.css           # CSS reset
└── components/
    ├── Header/                 # Static app header (title + subtitle)
    ├── Form/                   # Input form — title + hex color, calls createPalete()
    ├── ListColors/             # Grid that renders all CardColor items
    ├── CardColor/              # Single color card with delete button
    └── ListCategories/         # Category input and list (Enter key to submit)
```

Each component folder follows this structure:
```
ComponentName/
├── ComponentName.jsx   # Component logic and JSX
├── ComponentName.css   # Scoped styles
└── index.js            # Re-export for clean imports
```

## State Management

All state lives in `App.js` (class component). No external state library is used.

```js
state = {
  colors: [],      // Array of { title, text } objects
  categories: [],  // Array of category name strings
}
```

Key methods on `App`:
- `createPalete(title, text)` — appends a color to `colors`
- `createCategory(category)` — appends a category to `categories`
- `deletePalete(index)` — removes a color from `colors` by index

Callbacks are passed down as props to child components.

## Development Commands

```bash
npm start        # Start dev server at http://localhost:3000 (hot reload)
npm test         # Run tests in interactive watch mode
npm run build    # Production build → /build directory
npm run eject    # Eject CRA config (irreversible — avoid unless necessary)
```

## Code Conventions

- **Components:** Class components in `App.js`; functional components in all child components
- **File naming:** PascalCase for component files (`.jsx`), camelCase for utilities
- **CSS:** Each component has its own `.css` file imported directly in the `.jsx` file; no CSS modules or CSS-in-JS
- **Imports:** Components imported via their `index.js` re-export (e.g., `import Form from './components/Form'`)
- **No TypeScript:** The project uses plain JavaScript (`.js`/`.jsx`)
- **No linting config file:** ESLint uses `react-app` defaults configured in `package.json`

## Design System / Styling

Color palette used throughout the app:

| Token | Value | Usage |
|---|---|---|
| Primary | `#00adb5` | Buttons, accents |
| Dark | `#393e46` | Backgrounds, headers |
| Light | `#eeeeee` | Text on dark backgrounds |

Layout uses CSS Grid. Fonts: Verdana, Geneva, Tahoma, sans-serif.

## Testing

- Test files live next to the component they test (e.g., `App.test.js`)
- Uses `@testing-library/react` and `@testing-library/jest-dom`
- Run a single test: `npm test -- --testPathPattern=App`
- Currently only a basic smoke test exists (`App.test.js` checks that App renders without crashing)

## Git Workflow

- Main branch: `master` (also mirrored as `main` on remote)
- Feature branches follow the pattern: `claude/<description>-<id>`
- Commit messages have been written in Portuguese — maintain this convention when contributing

## Things to Avoid

- Do **not** run `npm run eject` — it's irreversible and exposes the full webpack/babel config
- Do **not** add TypeScript without explicit user instruction — this would require a full migration
- Do **not** introduce external state management (Redux, Zustand, etc.) unless explicitly requested
- Do **not** rename `.jsx` files to `.tsx` without migrating the whole project
