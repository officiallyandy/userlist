# CLAUDE.md

This file provides guidance for AI assistants working in this codebase.

## Project Overview

A Vue 2 single-page application that manages a simple user list. Users can be added via a form and marked as contacted using checkboxes.

## Tech Stack

- **Vue 2** (2.5.x) — component framework
- **Webpack 3** — bundler (via vue-cli webpack template)
- **Babel** — transpilation with `babel-preset-env` + `stage-2`
- **ESLint** — linting with `airbnb-base` + `eslint-plugin-vue`
- **Jest** — unit testing with `vue-jest` and `jest-serializer-vue`
- **PostCSS** — CSS processing with autoprefixer

## Repository Structure

```
userlist/
├── src/
│   ├── main.js               # App entry point — mounts Vue instance to #app
│   ├── App.vue               # Root component — renders <users>
│   ├── assets/
│   │   └── logo.png
│   └── components/
│       ├── users.vue         # Main component template + scoped styles
│       ├── users.js          # Component logic (external script for users.vue)
│       └── test.vue          # Sandbox/experimental component (not used in production)
├── build/                    # Webpack config files (do not modify without reason)
│   ├── webpack.base.conf.js
│   ├── webpack.dev.conf.js
│   ├── webpack.prod.conf.js
│   ├── build.js
│   ├── utils.js
│   ├── vue-loader.conf.js
│   └── check-versions.js
├── config/                   # Environment-specific build config
│   ├── index.js              # Dev server (port 8080) and build output (dist/) settings
│   ├── dev.env.js
│   ├── prod.env.js
│   └── test.env.js
├── static/                   # Static assets copied as-is to dist/
├── index.html                # HTML entry point
├── package.json
├── .babelrc
├── .eslintrc.js
└── .postcssrc.js
```

## Key Conventions

### Component structure
- The `users` component separates template/styles (`users.vue`) from logic (`users.js`) using `<script src="./users.js">`. This is an intentional pattern — keep them separate.
- Scoped styles (`<style scoped>`) are used in components to avoid class leakage.
- `test.vue` is an experimental/learning component. It is imported but commented out in `App.vue`. Do not use it in production features.

### Data model
Each user object has three fields:
```js
{ name: String, email: String, contacted: Boolean }
```
Note: `addUser` in `users.js` has a bug — it sets `contact: false` instead of `contacted: false`. Be aware when reading or extending this logic.

### ESLint
- Extends `airbnb-base` + `plugin:vue/essential`.
- `.vue` and `.js` extensions are omitted in imports.
- `no-param-reassign` is enabled but `state`, `acc`, and `e` are whitelisted.
- `no-debugger` is only an error in production.
- Run lint: `npm run lint`

### Babel
- Targets browsers `> 1%`, last 2 versions, not IE ≤ 8.
- `stage-2` preset is enabled — async/await, object spread, etc. are available.
- Test env uses `transform-es2015-modules-commonjs` for Jest compatibility.

## Development Commands

```bash
npm install          # Install dependencies
npm run dev          # Dev server with HMR at http://localhost:8080
npm run build        # Production build → dist/
npm run build --report  # Production build + bundle analyzer
npm run unit         # Run Jest unit tests with coverage
npm test             # Alias for npm run unit
npm run lint         # ESLint src/ and test/unit/
```

## Dev Server

- Host: `localhost`, port: `8080` (overridable via `process.env.HOST` / `process.env.PORT`)
- ESLint runs during webpack build (`useEslint: true`)
- Source maps enabled in dev (`cheap-module-eval-source-map`)

## Production Build

- Output: `dist/` directory
- Source maps included (`productionSourceMap: true`)
- Gzip disabled by default — enable by installing `compression-webpack-plugin` and setting `productionGzip: true` in `config/index.js`

## Testing

- Jest is configured at `test/unit/jest.conf.js` (directory exists but no tests are present yet).
- Vue files are transformed via `vue-jest`.
- Snapshots are serialized with `jest-serializer-vue`.

## Things to Watch Out For

1. **`contact` vs `contacted` bug** in `users.js:24` — new users are pushed with `contact: false` but the template and existing data use `contacted`.
2. `test.vue` is not wired into the app (commented out in `App.vue`) — do not treat it as production code.
3. No Vuex, no Vue Router — state is local to components.
4. No backend/API — all data is in-memory (no persistence).
