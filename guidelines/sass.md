# Sass Styling Guidelines

## Core Development Rules

- **Package Management**: [fill in here]
- **Code Quality**: Keep the code DRY (don't repeat yourself) with variables and mixins where styles need to be repeated; Use `!default` for configurable values in shared modules; Cap lines around 80 characters
- **Testing Requirements**: [fill in here]
- **Code Style**: Use 2-space indents; Stick to single-quoted strings, leading zeros on decimals, and unit-less 0 for lengths; Use lowercase, hyphen-delimited names for files, variables, mixins, and functions; Favour clear names over clever abbreviations; Prefix private members with `_` or `-` when hiding them

## Development Philosophy

- **Modularity**: Use a modular approach for features that may override global styling
- **Reusability**: Lean on flat, reusable classes (such as BEM-style naming or explicit component/state prefixes) rather than heavy element selectors

## Coding Best Practices

- **BEM**: Write styles using the BEM methodology (with only one hyphen between each term) and use the `&` symbol to keep stylesheets clean
- **Shallow Nesting**: Keep selector nesting shallow (avoiding deep chains)

## Sass Conventions

### Values

- Use clean hex values preferably, or RGBA values if necessary
- Wrap top-level numeric calculations in parentheses when needed

### Selectors and Ordering

- Put parent-specific declarations before nested rules
- Split comma-separated selectors across lines
- List all standard property declarations, anything that isn't an `@include` or a nested selector
- Group `@include`s at the end, as it makes it easier to read the entire selector

### Breakpoints

- Write breakpoints desktop-first, with desktop as the default styles, `tablet` as a `max-width` override and `mobile` as a later `max-width` override, so each smaller screen overrides the larger one
- Use these breakpoints: desktop `min-width: 1081px`, tablet `max-width: 1080px` and mobile `max-width: 720px`

### Modules

- Prefer `@use` with `index.scss` entry points instead of legacy `@import` so namespaces and overrides stay explicit

## System Architecture

- Organize partials into `base/`, `layout/`, `components/`, `pages/`, and `themes/`, compiled through a single entry file (like `global.scss`)
