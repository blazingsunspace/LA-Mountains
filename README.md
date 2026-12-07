# LA Mountains

A single-page, multilingual landing site about mountains, built with React, TypeScript and Vite. It has a parallax hero, a history section, a climbing section with tabs and a carousel, and a schedule, with a language selector and a light / dark / custom theme switch.

## Features

- Sections built as separate components: header and navigation, hero with parallax title, history, climb (tabs + carousel), schedule, footer
- Translations in 8 locales: English (`en`, `en-US`), German, French, Italian, Arabic, and Serbian in Cyrillic and Latin script
- Language detection in the browser and a language selector (i18next)
- Light, dark and custom colour themes
- Lazy-loaded images
- Styles written in SCSS, one stylesheet per component

## Tech stack

- React 18, TypeScript, Vite (SWC plugin)
- i18next, react-i18next, i18next-browser-languagedetector, i18next-http-backend
- Redux Toolkit, react-redux, redux-persist
- React Router
- Sass, styled-components
- ESLint

## Getting started

```bash
npm install
npm run dev        # start the Vite dev server
npm run build      # type-check and build to dist/
npm run preview    # serve the production build locally
npm run lint
```

## Translations

Translation files live in `src/Translation/<locale>.json`.

- `localazy.json` configures upload and download with the Localazy CLI.
- `npm run poeditor:download:translations` downloads translations from POEditor. It reads `PO_EDITOR_API_KEY` and `PO_EDITOR_PROJECT_ID` from a `.env` file.

## Project structure

```
LA-Mountains/
├── index.html
├── public/
└── src/
    ├── App.tsx              # router with the single Home route
    ├── Pages/Home/          # the landing page
    ├── Components/          # Header, Navigation, Mountain, History, Climb,
    │                        # Tabs, Carousel, Schedule, Footer, ThemeSwitch,
    │                        # LanguageSelector, i18n setup
    ├── Translation/         # one JSON file per locale
    ├── scripts/             # POEditor download script
    └── assets/              # fonts and images
```

## License

PolyForm Noncommercial 1.0.0 — see [LICENSE](LICENSE).
