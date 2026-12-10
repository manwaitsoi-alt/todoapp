# To-Do List App: Plan (v2, simplified)

Status: DRAFT, for discussion. No code written yet.

## 1. Goal
A simple personal page to track my tasks and each task's status: **Open, Pending, Done**.

## 2. Proposed solution
- **One file: `index.html`**, with plain HTML, CSS and JavaScript (no frameworks, no build step, no server).
- Open it by double-clicking. It runs fully offline.
- **Storage:** browser `localStorage`, so tasks persist across reloads.

## 3. Features
| Feature | Detail |
|---|---|
| Add task | Title (and an optional note); starts as **Open** |
| Change status | Dropdown or button on each task: Open / Pending / Done |
| Edit / delete | Inline edit, delete button |
| Filter | All / Open / Pending / Done, with a count for each |
| Persistence | Auto-save on every change |

Status meaning (proposed):
- **Open:** not started or in progress.
- **Pending:** blocked or waiting on someone or something.
- **Done:** finished.

## 4. Data model (one task)
- `id`
- `title`
- `note` (optional)
- `status` (`open` | `pending` | `done`)
- `createdAt`
- `updatedAt`

## 5. Build steps
1. Page skeleton and styling (add form, list, status filters).
2. Task logic: add, edit, change status, delete, save/load.
3. Test in the browser: add tasks, change statuses, reload to confirm persistence.
4. Review with me and adjust.

## 5b. Added in v3
- Required due date + time (`dueAt`) on every task; old tasks migrate to end of today.
- Alert 5 minutes before due: in-page popup (Dismiss only) plus a browser notification. Only works while the tab is open.
- Group by None / Day / Month / Year (collapsible headers); sort by due date asc/desc (default soonest first).
- Overdue open/pending tasks are highlighted red.
- Export / import JSON backup (replace or merge).

## 6. Dropped from v1
- Repeating tasks, sync across devices, accounts.
- (Reminders and due dates were dropped here originally; now added in v3 above.)

## 7. Optional later upgrades
- Reminders (browser notifications, which only work while the tab is open).
- Due dates.
- Export/import as JSON for backup.
- Installable PWA.

## 8. Open questions
1. Are reminders really out for now? (Assumed: yes.)
2. Are Open / Pending / Done the right three statuses and meanings?
3. Do you want an optional due date, even without reminders? (Default: no.)
