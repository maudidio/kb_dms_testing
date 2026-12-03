# Documentation index

This repository holds the guidelines and documentation for the hotel booking application.
Agents (Designer, Coder, Code reviewer, Tester) read this file first to find the documents
that apply to their task. Keep it up to date whenever a document is added, renamed or removed.

## How to use this index

- Read the **When to read it** column and open every document that matches the change.
- Treat documents under **Guidelines** as rules: apply them and name them in the design.
- Treat documents under **Reference** as background: use them to understand the application.

## Guidelines (rules to follow)

| Document | Covers | When to read it |
|---|---|---|
| [guidelines.md](guidelines.md) | Homepage development guidelines: alphabetical menu ordering, menu item icons, consistent menu presentation, clear labels, responsive layout, accessibility. Also usable as acceptance criteria when reviewing. | Any change to the homepage, navigation or menus, or to UI that appears on the homepage. |

## Reference (background)

| Document | Covers | When to read it |
|---|---|---|
| [overview.txt](overview.txt) | What the application is and does: features, technology (Next.js, Supabase, Auth.js, Zod), main user flows (offers, booking, rooms, checkout, authentication). | When you need to understand the application or where a feature belongs. |

## Adding a document

1. Add the file to this repository (use a descriptive name such as `ui-menu-guidelines.md`).
2. Add one row to the right table above: the file, what it covers, and when to read it.
3. Keep each document focused on one topic, so the "when to read it" line stays accurate.
