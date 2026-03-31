# Key Components

## 1. Portal Site (`index.html`)

The main entry point and showcase page for all TodoMVC implementations.

**Technologies:**
- Bootstrap 3 (responsive grid layout)
- Polymer Web Components (`paper-tabs`, `iron-pages`) for tabbed navigation
- Web Components polyfill (`webcomponentsjs`)
- PrefixFree (CSS prefix automation)

**Features:**
- Three-tab navigation: **JavaScript**, **Compile-to-JS**, **Labs**
- Links to each framework's example app
- Social sharing meta tags (Twitter Cards, OpenGraph)
- Responsive design for mobile/desktop

## 2. Learning Sidebar (`site-assets/learn.js`)

A dynamic sidebar that appears when viewing individual framework examples. It provides contextual documentation and resources.

**Data Source:** `learn.json` — a comprehensive JSON file containing metadata for every framework:
- Framework name and description
- Homepage URL
- Example links
- Categorized resource links (Official Docs, Articles, Community)

**Behavior:**
- Detects which example the user is viewing
- Loads and renders the appropriate framework info from `learn.json`
- Displays links to documentation, tutorials, and community resources

## 3. Express.js Server (`server.js`)

A minimal static file server for local development.

```javascript
var app = express();
app.use(express.static(__dirname));       // Serve all files
app.use(favicon(__dirname + '/site-assets/favicon.ico'));
```

**Key Details:**
- Serves the entire project root as static files
- Supports dynamic `learn.json` backend configuration
- Used by both `gulp serve` (port 8080) and `gulp test-server` (port 8000)

## 4. Gulp Build System (`gulpfile.js`)

The production build pipeline for the portal site.

**Tasks:**

| Task | Description |
|---|---|
| `default` | Full production build |
| `jshint` | Lint `site-assets/*.js` with JSHint |
| `images` | Optimize images with imagemin (progressive, interlaced) |
| `copy` | Copy examples, bower_components, learn.json, CNAME to `dist/` |
| `styles` | Auto-prefix CSS with Autoprefixer for browser compatibility |
| `html` | Bundle and optimize `index.html` assets with useref + Vulcanize |
| `clean` | Remove `.tmp` and `dist` build artifacts |
| `serve` | Launch dev server on port 8080 |
| `test-server` | Launch test server on port 8000 |
| `pagespeed` | Run Google PageSpeed Insights against todomvc.com |

**Build Order:** `clean` -> `[styles, copy]` -> `[jshint, html, images]`

## 5. Cypress E2E Tests (`cypress/integration/spec.js`)

The primary automated testing framework for validating framework examples.

**Configuration (`cypress.json`):**
- Tests run against `http://localhost:8000`
- Framework under test is specified via `CYPRESS_framework` env var

**Test Coverage:**
- Adding new todos
- Marking todos complete/incomplete
- Editing todos (double-click, Enter, Escape, blur)
- Deleting todos
- Filtering (All, Active, Completed)
- Persistence (localStorage)
- Counter display
- Clear completed button

**CI Integration:**
- Travis CI runs each framework example as a parallel job
- `npm run test` = start server + run Cypress
- `npm run test:record` = test + record to Cypress Dashboard

## 6. Selenium WebDriver Tests (`tests/test.js`)

A comprehensive legacy test suite using Selenium WebDriver.

**Key Files:**

| File | Purpose |
|---|---|
| `test.js` | Main test suite with all TodoMVC behavior tests |
| `page.js` | Page Object Model — encapsulates DOM interactions (strict mode) |
| `pageLaxMode.js` | Page Object Model — relaxed selectors for non-standard implementations |
| `testOperations.js` | Assertion helpers (item count, completed states, visibility, etc.) |
| `cya.js` | "Check Your App" — orchestrator that runs tests against all frameworks |
| `allTests.js` | Aggregates all framework test configurations |
| `framework-path-lookup.js` | Maps framework names to their URL paths |
| `knownIssues.js` | Documents known test failures per framework |
| `excluded.js` | Frameworks excluded from automated testing |

**Test Sections:**
1. **Page Load** — Focus on input field
2. **No Todos** — `#main` and `#footer` hidden
3. **New Todo** — Add, trim, clear input, show sections
4. **Mark All Complete** — Toggle all, update checkbox state
5. **Item** — Mark/unmark individual items
6. **Editing** — Save on Enter/blur, trim, delete if empty, cancel on Escape
7. **Counter** — Display active item count
8. **Clear Completed** — Button text, remove items, visibility
9. **Persistence** — Data survives page reload
10. **Routing** — Active/Completed filters, back button, highlight current filter

## 7. Application Specification (`app-spec.md`)

The formal specification that all framework implementations must follow. Defines:
- Directory structure conventions
- README requirements
- Dependency management (npm with `todomvc-common` and `todomvc-app-css`)
- Code style guidelines
- Complete functional requirements for every UI element

## 8. Configuration Files

| File | Purpose |
|---|---|
| `.editorconfig` | Editor formatting rules (indentation, line endings, etc.) |
| `.jscsrc` | JSCS code style checker configuration |
| `.jshintrc` | JSHint linter rules |
| `.jshintignore` | Paths excluded from JSHint |
| `.travis.yml` | Travis CI configuration with per-framework parallel test jobs |
| `circle.yml` | Circle CI configuration |
| `cypress.json` | Cypress test runner configuration |
| `.gitattributes` | Git file handling rules |
| `.gitignore` | Files/directories excluded from version control |
| `CNAME` | Custom domain mapping for GitHub Pages |
| `.nojekyll` | Disables Jekyll processing on GitHub Pages |

## 9. Bower Components (`bower_components/`)

Frontend dependencies managed by Bower for the portal site:

| Package | Version | Purpose |
|---|---|---|
| `jquery` | ~2.1.0 | DOM manipulation |
| `bootstrap` | ~3.2.0 | CSS framework and responsive grid |
| `paper-tabs` | ~1.0.10 | Polymer tab component |
| `iron-pages` | ~1.0.3 | Polymer page switching component |
| `webcomponentsjs` | ~0.7.17 | Web Components polyfills |
| `prefixfree` | (dev) | Automatic CSS vendor prefixing |

## 10. npm Dependencies

### Production
| Package | Purpose |
|---|---|
| `express` | Static file server |

### Development
| Package | Purpose |
|---|---|
| `cypress` | E2E test framework |
| `gulp` + plugins | Build pipeline (autoprefixer, imagemin, jshint, useref, vulcanize, etc.) |
| `npm-run-all` | Run multiple npm scripts in parallel |
| `start-server-and-test` | Start server, wait for it, then run tests |
| `chalk`, `figlet`, `console.table` | CLI output formatting |
| `bluebird` | Promise library |
| `ramda` | Functional utility library |
| `minimist` | CLI argument parsing |
| `serve-favicon` | Favicon middleware |
