# Overview

## What is TodoMVC?

**TodoMVC** is an open-source project created by [Addy Osmani](https://github.com/addyosmani) that provides the same Todo application implemented across dozens of popular JavaScript MV* frameworks. It serves as a "Rosetta Stone" for comparing how different frameworks approach building a standard web application.

## Goals

- **Framework Comparison**: Help developers evaluate and compare JavaScript MV* frameworks by implementing a consistent Todo app in each one.
- **Learning Resource**: Act as a gateway for developers to understand how basic applications are structured in various frameworks.
- **Benchmarking**: Officially used in cross-browser benchmarks such as [Speedometer](https://browserbench.org/Speedometer3.0/).
- **Consistency**: Enforce a strict [application specification](https://github.com/kirancvk2018/todomvc1/blob/master/app-spec.md) so all implementations look and behave identically.

## Todo App Specification (Summary)

Every TodoMVC implementation must support:

| Feature | Description |
|---|---|
| **New Todo** | Add items via an input field at the top; Enter to submit, auto-trim, and clear input |
| **Mark All Complete** | Toggle all todos complete/incomplete via a checkbox |
| **Editing** | Double-click a label to edit; save on Enter/blur; cancel on Escape; delete if empty |
| **Delete** | Hover to reveal a destroy button on each item |
| **Counter** | Display count of active items (e.g., "2 items left") |
| **Clear Completed** | Button to remove all completed todos; hidden when none are completed |
| **Persistence** | Save todos to `localStorage` using the key `todos-[framework]` |
| **Routing** | Filter by `#/`, `#/active`, `#/completed` with URL persistence on reload |

## Supported Frameworks

### JavaScript (Pure)
React, React Redux, Vue.js, Preact, Backbone.js, Angular, Ember.js, Lit, KnockoutJS, Dojo, Knockback.js, CanJS, Polymer, Mithril, Marionette.js, jQuery, Vanilla JS (ES5 & ES6), and more.

### Compile-to-JS
Svelte, GWT, Closure, Elm, AngularDart, TypeScript + Backbone/Angular/React, Reagent (ClojureScript), Scala.js + Binding.scala, js_of_ocaml, Humble + GopherJS.

### Labs (Experimental)
Backbone + RequireJS, AngularJS + RequireJS, KnockoutJS + RequireJS, CanJS + RequireJS, Lavaca + RequireJS, Aurelia, Ractive, Enyo + Backbone, Exoskeleton, jsBlocks, Dijon, cujoJS, DUEL, Riot.js, Web Components.

## Team

| Member | Role |
|---|---|
| Addy Osmani | Founder / Lead |
| Sindre Sorhus | Lead Developer |
| Pascal Hartig | Developer |
| Stephen Sawchuk | Developer |
| Colin Eberhardt | Developer (automated test suite) |
| Sam Saccone | Developer |
| Arthur Verschaeve | Developer |
| Fady Samir Sadek | Developer / Maintenance Lead |
| Gianni Chiappetta | Logo Designer |

## License

MIT License - see [license.md](https://github.com/kirancvk2018/todomvc1/blob/master/license.md)
