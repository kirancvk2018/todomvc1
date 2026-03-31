# Architecture

## High-Level Design

TodoMVC is structured as a **static showcase site** backed by an Express.js development server. The main site (`index.html`) acts as a portal that links to individual framework implementations, each self-contained under `examples/`.

```
                +--------------------------+
                |     index.html (Portal)  |
                |  - Framework categories  |
                |  - Paper Tabs UI         |
                |  - Learn.js sidebar      |
                +-----------+--------------+
                            |
              +-------------+-------------+
              |             |             |
         JavaScript    Compile-to-JS    Labs
              |             |             |
     +--------+------+  +--+---+   +-----+-----+
     | react/        |  |svelte|   |backbone_   |
     | vue/          |  |elm/  |   | require/   |
     | backbone/     |  |gwt/  |   |aurelia/    |
     | angular/      |  | ...  |   | ...        |
     | ...           |  +------+   +-----------+
     +---------------+

Each example/ directory is a standalone Todo app
with its own index.html, JS, CSS, and dependencies.
```

## Key Architectural Concepts

### 1. Portal Site (index.html)

The root `index.html` is the main landing page built with:
- **Bootstrap 3** for responsive layout
- **Polymer Web Components** (`paper-tabs`, `iron-pages`) for the tabbed framework selector
- **learn.js** - A dynamic sidebar that loads framework metadata from `learn.json` and displays documentation links, community resources, and descriptions when a user selects a framework example

### 2. Framework Examples (`examples/`)

Each subdirectory under `examples/` is a **completely independent** Todo application. They share:
- A common visual design via `todomvc-app-css` (npm package)
- Common utility code via `todomvc-common` (npm package)  
- The same functional specification ([app-spec.md](https://github.com/kirancvk2018/todomvc1/blob/master/app-spec.md))

But each uses its own framework's idioms for:
- State management (models, stores, observables, signals, etc.)
- View rendering (templates, virtual DOM, compiled components, etc.)
- Routing (framework-native or Flatiron Director fallback)
- Data persistence (framework sync or vanilla `localStorage`)

### 3. Development Server (`server.js`)

A minimal **Express.js** static file server that:
- Serves the entire project directory as static files
- Serves the favicon
- Exposes `learn.json` data for the learning sidebar
- Runs on port `8080` (serve) or `8000` (test-server)

### 4. Build System (`gulpfile.js`)

A **Gulp 3** pipeline used for production builds of the portal site:

| Task | Purpose |
|---|---|
| `jshint` | Lint site-assets JavaScript |
| `images` | Optimize PNG/JPG/SVG images |
| `copy` | Copy examples, bower_components, and static assets to `dist/` |
| `styles` | Auto-prefix CSS for cross-browser support |
| `html` | Concatenate/optimize assets referenced in `index.html` via `useref` + `vulcanize` |
| `clean` | Remove `.tmp` and `dist` directories |
| `default` | Full production build (clean -> styles, copy -> jshint, html, images) |
| `serve` | Start dev server on port 8080 |
| `test-server` | Start test server on port 8000 |

### 5. Testing Infrastructure

Two parallel testing approaches:

#### Cypress (E2E - Primary)
- Located in `cypress/integration/spec.js`
- Configured via `cypress.json`
- Runs against the dev server at `localhost:8000`
- Tests Todo CRUD operations, routing, and persistence
- Framework under test is set via `CYPRESS_framework` environment variable

#### Selenium WebDriver (Legacy)
- Located in `tests/test.js`
- Uses `selenium-webdriver` with Chrome
- Comprehensive test suite covering: new todo, mark all complete, editing, counter, clear completed, persistence, and routing
- Can run against all frameworks via `tests/cya.js`

### 6. CI/CD

- **Travis CI** (`.travis.yml`): Runs Cypress tests in parallel for each framework example as separate jobs
- **Circle CI** (`circle.yml`): Alternative CI configuration

### 7. Dependency Management

| Tool | Scope |
|---|---|
| **npm** (`package.json`) | Dev tooling: Gulp, Cypress, Express, utilities |
| **Bower** (`bower.json`) | Portal site frontend: jQuery, Bootstrap, Polymer components |
| **Per-example npm** | Each example manages its own dependencies (e.g., React, Vue, Angular) |

## Data Flow

```
User visits index.html
  -> Selects framework tab (JavaScript / Compile-to-JS / Labs)
  -> Clicks a framework link
  -> Navigates to examples/{framework}/
  -> Interacts with standalone Todo app
  -> learn.js loads learn.json metadata
  -> Sidebar shows framework docs/resources
```

## Design Principles

1. **Isolation**: Each framework example is self-contained and independent
2. **Consistency**: All implementations follow the same visual design and functional spec
3. **Unminified Source**: Source code is kept unminified for readability and learning
4. **Progressive Enhancement**: The portal uses Web Components with polyfills for broad browser support
