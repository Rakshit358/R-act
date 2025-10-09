## Ract.js

A lightweight React-like library built from scratch to understand virtual DOM, fibers, reconciliation, and hooks.

### Features

- Virtual DOM & Fiber Architecture – Efficiently update the DOM using a fiber tree.

- Function Components – Supports simple function components.

- Hooks – useState implementation for stateful components.

- Incremental Rendering – Render in chunks using requestIdleCallback to avoid blocking the main thread.


### How it Works

- Builds a fiber tree (virtual DOM).

- Reconciliation compares old and new fiber trees.

- Uses effect tags (PLACEMENT, UPDATE, DELETION) to update the real DOM efficiently.

- Stateful function components via useState.

- Incremental rendering to keep UI responsive.
