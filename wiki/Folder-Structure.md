# Folder Structure

## Root Directory

```
todomvc1/
├── index.html              # Main portal/landing page
├── learn.html              # Learning resources page template
├── learn.json              # Framework metadata (descriptions, links, examples)
├── learn.template.json     # Template for learn.json entries
├── server.js               # Express.js development server
├── gulpfile.js             # Gulp build pipeline for the portal site
├── package.json            # npm dependencies (dev tooling, server, testing)
├── package-lock.json       # npm lockfile
├── bower.json              # Bower dependencies (portal frontend libs)
├── cypress.json            # Cypress E2E test configuration
│
├── examples/               # Framework implementations (46 directories)
├── bower_components/       # Bower-managed frontend libraries
├── cypress/                # Cypress test suite
├── tests/                  # Selenium WebDriver test suite
├── site-assets/            # Portal site CSS, JS, images
├── media/                  # Branding assets (logos, icons)
├── tasks/                  # Grunt task runner (auxiliary)
├── tooling/                # Tooling utilities
│
├── app-spec.md             # Formal Todo app specification
├── readme.md               # Project README
├── contributing.md          # Contribution guidelines
├── codestyle.md            # Code style guide
├── changelog.md            # Version changelog
├── code-of-conduct.md     # Contributor code of conduct
├── license.md              # MIT license
│
├── .travis.yml             # Travis CI config (Cypress per-framework jobs)
├── circle.yml              # Circle CI config
├── .editorconfig           # Editor formatting rules
├── .gitattributes          # Git attributes
├── .gitignore              # Git ignore rules
├── .jscsrc                 # JSCS linter config
├── .jshintrc               # JSHint linter config
├── .jshintignore           # JSHint ignore paths
├── .mailmap                # Git mailmap for author normalization
├── .nojekyll               # Disable Jekyll processing (GitHub Pages)
├── CNAME                   # Custom domain for GitHub Pages
└── test-runner.sh          # Shell script test runner
```

## `examples/` Directory

Each subdirectory is an independent Todo app implementation. There are **46 framework examples** organized into three categories:

### JavaScript (Pure)
| Directory | Framework |
|---|---|
| `angular/` | Angular (latest) |
| `backbone/` | Backbone.js |
| `backbone_marionette/` | Marionette.js |
| `canjs/` | CanJS |
| `dojo/` | Dojo Toolkit |
| `emberjs/` | Ember.js |
| `javascript-es5/` | Vanilla JS (ES5) |
| `javascript-es6/` | Vanilla JS (ES6) |
| `jquery/` | jQuery |
| `knockback/` | Knockback.js |
| `knockoutjs/` | KnockoutJS |
| `lit/` | Lit |
| `mithril/` | Mithril |
| `polymer/` | Polymer |
| `preact/` | Preact |
| `ractive/` | Ractive |
| `react/` | React |
| `react-redux/` | React + Redux |
| `riotjs/` | Riot.js |
| `vue/` | Vue.js |
| `web-components/` | Web Components |

### Compile-to-JS
| Directory | Framework/Language |
|---|---|
| `angular-dart/` | AngularDart |
| `binding-scala/` | Scala.js + Binding.scala |
| `closure/` | Google Closure |
| `elm/` | Elm |
| `gwt/` | Google Web Toolkit |
| `js_of_ocaml/` | js_of_ocaml (OCaml) |
| `reagent/` | Reagent (ClojureScript) |
| `svelte/` | Svelte |
| `typescript-angular/` | TypeScript + AngularJS |
| `typescript-backbone/` | TypeScript + Backbone.js |
| `typescript-react/` | TypeScript + React |

### Labs / RequireJS Variants / Others
| Directory | Framework |
|---|---|
| `angularjs_require/` | AngularJS + RequireJS |
| `aurelia/` | Aurelia |
| `backbone_require/` | Backbone.js + RequireJS |
| `canjs_require/` | CanJS + RequireJS |
| `cujo/` | cujoJS |
| `dijon/` | Dijon |
| `duel/` | DUEL |
| `emberjs_require/` | Ember.js + RequireJS |
| `enyo_backbone/` | Enyo + Backbone |
| `exoskeleton/` | Exoskeleton |
| `jsblocks/` | jsBlocks |
| `knockoutjs_require/` | KnockoutJS + RequireJS |
| `lavaca_require/` | Lavaca + RequireJS |

### Typical Example Structure

Each example generally follows this pattern:

```
examples/{framework}/
├── index.html          # Entry point HTML
├── package.json        # Framework-specific dependencies
├── node_modules/       # Installed dependencies
├── dist/               # Built output (for modern frameworks)
├── css/
│   └── app.css         # App-specific styles
├── js/
│   ├── app.js          # Main application entry
│   ├── models/         # Data models
│   ├── views/          # View components
│   └── controllers/    # Controllers (if applicable)
└── readme.md           # Framework-specific README
```

## `cypress/` Directory

```
cypress/
├── integration/
│   └── spec.js         # Main Cypress E2E test spec
├── fixtures/           # Test fixture data
├── plugins/            # Cypress plugins
└── support/            # Custom commands and support files
```

## `tests/` Directory

```
tests/
├── test.js             # Main Selenium WebDriver test suite
├── page.js             # Page Object Model for strict mode
├── pageLaxMode.js      # Page Object Model for lax mode
├── testOperations.js   # Test assertion helpers
├── allTests.js         # All framework test runner
├── cya.js              # "Check Your App" - run tests on all examples
├── framework-path-lookup.js  # Maps framework names to URL paths
├── knownIssues.js      # Documented known test failures
├── excluded.js         # Frameworks excluded from testing
├── memory.js           # Memory profiling tests
├── memory-exceptions.json  # Memory test exceptions
├── run.sh              # Shell runner
├── package.json        # Test-specific dependencies
└── README.md           # Test documentation
```

## `site-assets/` Directory

```
site-assets/
├── main.css            # Portal site stylesheet
├── main.js             # Portal site JavaScript (tab switching, etc.)
├── learn.js            # Learning sidebar logic (loads learn.json)
├── lodash.custom.js    # Custom Lodash build for utilities
├── logo.svg            # SVG logo
├── logo-icon.png       # Icon logo
├── favicon.ico         # Browser favicon
├── screenshot.png      # Screenshot for social sharing meta tags
└── editcloud9.png      # Cloud9 editor integration image
```

## `media/` Directory

```
media/
├── logo.png            # Main PNG logo
├── logo.svg            # Main SVG logo
├── logo.ai             # Adobe Illustrator logo source
├── icon.png            # Large icon
├── icon-small.png      # Small icon
├── icon-bg.png         # Icon with background
├── icon-bg.jpg         # Icon with background (JPEG)
├── symbol.png          # Symbol mark
├── symbol.svg          # Symbol mark (SVG)
└── symbol.ai           # Symbol mark (Illustrator source)
```
