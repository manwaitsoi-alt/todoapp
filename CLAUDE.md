# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A single-page personal to-do app. The whole app is one file, [index.html](index.html), with inline CSS and vanilla JS, plus small PWA support files (see PWA below). There is no framework, build step, package manager, linter or test suite, and no server. [PLAN.md](PLAN.md) has the spec and scope notes. Check it before adding features: sync and accounts were deliberately dropped (reminders and due dates were added in v3).

## Running

Open `index.html` directly in a browser (double-click, or `open index.html`). To verify a change, add, edit and reload tasks in the browser. State lives in `localStorage`.

## PWA

The app is installable, but only when served over https (or localhost), not from `file://`. Extra files: `manifest.webmanifest`, `sw.js` (network-first app-shell cache), and `icons/` (`icon.svg` plus generated PNGs). Bump `CACHE` in `sw.js` and add any new shell files to its `SHELL` list when shipping changes. The service worker is registered only on http(s). On installed/Android PWAs notifications go through `swReg.showNotification`. Alerts still only fire while the app is open or running in the background, since there is no push server.

## Architecture

All logic is one IIFE in the `<script>` block of `index.html`.

- **State:** the module-level `tasks` array, plus the UI state `filter` (`all|open|pending|done`) and `editingId`. Persisted as JSON in `localStorage` under the key `todo.tasks.v1`. Changing the stored shape incompatibly means bumping that key or migrating in `load()`.
- **Task shape:** `{id, title, note, priority, status, createdAt, updatedAt, dueAt, alerted}`. `dueAt` is epoch ms and required; `load()`/`normalize()` give older tasks end-of-today with `alerted: true`. `alerted` is reset when the due date is edited or a done task is reopened. `checkAlerts()` (run on a 30s `setInterval`, on tab focus and after mutations) fires the popup and `Notification` 5 minutes before `dueAt`. View prefs `theme` (`system|light|dark`, sets `data-theme` on `<html>`) and `layout` (`auto|desktop|tablet|phone`; `applyLayout()` always resolves it to `data-layout=desktop|tablet|phone`, and layout CSS keys off that attribute, not media queries). View prefs `group` (`none|day|month|year`) and `sortDir` (`asc|desc`) live in `localStorage` key `todo.prefs.v1`. `status` is `open|pending|done` and `priority` is `low|medium|high`. Tasks saved before priorities existed have no `priority`, so always read it through `prio(t)`, which falls back to `medium`.
- **Render model:** every mutation follows the same flow: change `tasks`, call `save()`, then `render()`. `render()` rebuilds the progress bar, filter tabs, list and footer from scratch with DOM-building helpers (`el`, `iconBtn`), not templates. Inline editing is done by `renderTask` returning a form when `editingId === t.id`.
- **Ordering:** `sortTasks` orders by `dueAt` (direction `sortDir`), with priority then newest created as tie-breakers; done tasks are dimmed, not moved. With grouping on, `render()` inserts collapsible group headers keyed by day/month/year. Sorting happens at render time and the stored array order is not meaningful.
- **Styling:** CSS custom properties in `:root` define the status colors (`--open`, `--pending`, `--done`) and priority colors (`--p-*`). Dark mode comes from `prefers-color-scheme`. Each `.task` picks its accent from `data-status`. Keep status and priority UI driven by those attributes and variables.
- **Safety:** user text is always inserted with `textContent` (via `el`), never `innerHTML`. Only the static `ICONS` SVG strings use `innerHTML`. Keep it that way.
