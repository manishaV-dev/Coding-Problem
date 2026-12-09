# Machine Coding Practice

A collection of hands-on solutions and low-level design implementations for technical machine coding rounds.

## Goals

- Write clean, modular, and maintainable code under interview time constraints.
- Focus on core fundamentals: state management, DOM/UI performance, edge-case handling, and reusability.
- Separate **Must Have** requirements from **Good to Have** enhancements (caching, debouncing, keyboard navigation, accessibility, etc.).

## Problems

| # | Problem | Tech Stack | Notes |
| --- | --- | --- | --- |
| 1 | [Autocomplete](./Autocomplete/readme.md) | Vanilla JS, HTML, CSS | Search suggestions, selection, debouncing/caching |

## Structure

Each problem lives in its own directory and typically includes:

- `readme.md` — Problem statement, tech stack, **Must Have**, and **Good to Have** requirements.
- `index.html` / `app.js` / styles — Self-contained implementation that can be opened directly in a browser or served locally.

## Approach Checklist

1. **Clarify requirements** — Break down Must Haves vs. Good to Haves before coding.
2. **Design data flow** — Keep UI rendering decoupled from state and API/data logic.
3. **Handle edge cases** — Empty states, rapid input, error states, and keyboard interactions.
4. **Optimize & polish** — Debouncing, request cancellation/caching, and clean styling.
