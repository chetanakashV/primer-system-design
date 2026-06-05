# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static single-page web reader for the [System Design Primer](https://github.com/donnemartin/system-design-primer) README. The goal is to make navigating the lengthy README more comfortable by adding a sticky sidebar TOC, section filtering, smooth scrolling, and a polished dark-themed UI — without any build step or external dependencies.

## Architecture

The entire application lives in a single file: **`index.html`**. There is no build tool, no bundler, no framework, and no package manager.

The file has three logical sections:

1. **CSS** (inside `<style>`, lines ~7–620) — All styles using CSS custom properties defined on `:root`. Layout is a CSS Grid two-column shell: `aside.sidebar` + `.content`. Responsive breakpoints collapse to a mobile toolbar + overlay sidebar below ~768 px.

2. **HTML body** (lines ~622–1856) — Static markup. The sidebar TOC (`nav.toc`) contains pre-generated `<a class="nav-link" data-target="<heading-id">` elements. The main `.markdown-body` area contains the full README content converted to HTML, with each heading given an `id` attribute matching the corresponding `data-target` values.

3. **JavaScript** (inside `<script>`, lines ~1857–1947) — Vanilla JS, no libraries. Key behaviors:
   - `IntersectionObserver` on all `h2–h6` inside `.markdown-body` drives active-link highlighting in the sidebar.
   - `filterInput` (`data-filter-input`) filters nav links by toggling `.is-hidden`.
   - `sidebarToggle` (`data-sidebar-toggle`) controls mobile sidebar via `.is-open`.
   - Scroll listener shows/hides the floating "back to top" button (`data-top-fab`) past 500 px.
   - `activeLinkById` is a `Map<heading-id, navLinkElement>` built once at load for O(1) active-link lookups.

## How to Run

Open `index.html` directly in a browser — no server required. For live-reload during development, any static file server works:

```
npx serve .
# or
python -m http.server
```

## Key Conventions

- **No build step** — all changes are made directly in `index.html`.
- **CSS custom properties** for theming are all on `:root`; avoid hardcoded colors elsewhere.
- **`data-*` attributes** are used as JS hooks; class names are for styling only. Never rely on class names in JS selectors for behaviour.
- The sidebar TOC and the heading `id` attributes must stay in sync: each `nav-link`'s `href="#<id>"` and `data-target="<id>"` must match the corresponding heading's `id` in `.markdown-body`.
- The current branch (`feat/autoScroll`) is adding auto-scroll behaviour to keep the active sidebar link visible when the user scrolls the page.
