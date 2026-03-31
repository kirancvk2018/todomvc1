# How to Run

## Prerequisites

- **Node.js** v8.17.0+ (specified in `package.json` engines)
- **npm** v6+ (recommended)
- **Bower** (for portal site frontend dependencies, if not already installed)

## Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/kirancvk2018/todomvc1.git
cd todomvc1
```

### 2. Install Dependencies

```bash
# Install npm dependencies (server, build tools, testing)
npm install

# Install Bower dependencies (portal site frontend libraries)
# If bower is not globally installed:
npx bower install
```

### 3. Start the Development Server

```bash
# Option A: Using Gulp (port 8080)
npm run gulp serve

# Option B: Using the test server (port 8000)
npm run server
```

Then open your browser to:
- **Portal site:** `http://localhost:8080` (serve) or `http://localhost:8000` (server)
- **Specific framework:** `http://localhost:8080/examples/{framework}/` (e.g., `examples/react/dist/`)

## Running Individual Examples

Each example under `examples/` can also be viewed directly by navigating to its path when the server is running:

| Framework | URL Path |
|---|---|
| React | `/examples/react/dist/` |
| Vue.js | `/examples/vue/dist/` |
| Angular | `/examples/angular/dist/browser/` |
| Backbone.js | `/examples/backbone/dist/` |
| Ember.js | `/examples/emberjs/todomvc/dist/` |
| Svelte | `/examples/svelte/dist/` |
| Vanilla JS (ES5) | `/examples/javascript-es5/` |
| jQuery | `/examples/jquery/` |
| KnockoutJS | `/examples/knockoutjs/` |

> **Note:** Modern framework examples (React, Vue, Angular, Svelte, etc.) serve from a `dist/` subfolder containing pre-built output. Legacy examples serve directly from their root.

## Running Tests

### Cypress E2E Tests (Primary)

```bash
# Run Cypress tests against the default framework
npm test

# Run Cypress with interactive UI
npm run cy:open

# Run Cypress headlessly
npm run cy:run

# Run tests with Cypress Dashboard recording
npm run test:record

# Test a specific framework by setting the env variable
CYPRESS_framework=react npm test
```

### Selenium WebDriver Tests (Legacy)

```bash
# Navigate to the tests directory
cd tests

# Install test dependencies
npm install

# Run tests against all frameworks
node cya.js

# Or use the shell runner
bash run.sh
```

> **Note:** Selenium tests require Chrome/ChromeDriver to be installed. Set `CHROME_PATH` environment variable if Chrome is in a non-standard location.

### Test All Frameworks

```bash
# Run tests against every framework (via the test orchestrator)
npm run test:all
```

## Building for Production

The Gulp build pipeline creates an optimized version of the portal site in `dist/`:

```bash
# Full production build
npm run gulp

# This runs: clean -> styles, copy -> jshint, html, images
# Output goes to dist/
```

### Individual Build Tasks

```bash
# Lint site JavaScript
npm run gulp jshint

# Optimize images
npm run gulp images

# Compile and auto-prefix CSS
npm run gulp styles

# Bundle HTML assets
npm run gulp html

# Clean build artifacts
npm run gulp clean
```

## Running PageSpeed Insights

```bash
npm run gulp pagespeed
```

This runs Google PageSpeed Insights against `https://todomvc.com` with a mobile strategy.

## CI/CD

### Travis CI

The project uses Travis CI (`.travis.yml`) which:
1. Installs dependencies with `npm ci`
2. Runs Cypress tests for each framework example as **parallel jobs**
3. Each job sets `CYPRESS_framework={name}` and runs `npm test`

### Circle CI

An alternative CI configuration is available in `circle.yml`.

## Troubleshooting

### Common Issues

| Issue | Solution |
|---|---|
| `npm install` fails | Ensure Node.js v8.17+ is installed; try `npm install --legacy-peer-deps` |
| Bower not found | Install globally: `npm install -g bower`, or use `npx bower install` |
| Gulp command not found | Use `npm run gulp` instead of bare `gulp` |
| Port already in use | Kill the process on port 8080/8000 or change the port in `gulpfile.js` |
| Cypress tests fail | Ensure the dev server is running on port 8000 before running tests |
| Chrome not found (Selenium) | Set `CHROME_PATH` env variable to your Chrome binary path |

### Environment Variables

| Variable | Purpose | Default |
|---|---|---|
| `CYPRESS_framework` | Framework to test with Cypress | (none - tests default app) |
| `CHROME_PATH` | Chrome binary path for Selenium tests | System default |
| `GH_OAUTH_TOKEN` | GitHub token for CI deployments | (CI only) |
