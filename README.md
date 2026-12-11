# Inline

**[Launch Live App →](https://closedlinks.github.io/inline.github.io/)**

A minimalist, single-file to-do list web app with natural language task parsing, local storage persistence, and calendar integration.

## Features

* **Natural Language Quick-Add:** Type tasks in a single line (e.g., `Call mom tomorrow 5pm !2 #family`) to automatically extract due dates, times, priority levels, and tags with live preview hints.
* **7-Day Week Strip:** Interactive weekly overview showing daily task indicators and one-click day filtering.
* **Smart Filtering & Search:** Filter tasks by status (`All`, `Open`, `Today`, `Upcoming`, `Done`), click `#tags` to filter by category, or search across task titles and notes.
* **Task Details & Subtasks:** Expand any task (`⋯`) to add freeform notes and checkable subtasks.
* **Drag-and-Drop & Inline Editing:** Drag tasks to reorder your list, or double-click any task title to edit and re-parse its text, date, priority, or tags.
* **Calendar Export:** Send dated tasks directly to **Google Calendar** or **Outlook**, or copy individual/all open dated tasks to your clipboard in `.ics` format.
* **Zero-Dependency & Offline-Ready:** Built entirely in a single `index.html` file with automatic `localStorage` saving, undo toasts, and automatic/manual light & dark themes.

## Quick-Add Syntax

| Syntax | Example | Result |
| :--- | :--- | :--- |
| **Relative Dates** | `today`, `tonight`, `tomorrow`, `tmr`, `in 3 days`, `in 2 weeks` | Sets the corresponding due date |
| **Weekdays** | `fri`, `next monday`, `on sunday` | Sets due date to the next matching day |
| **ISO Dates** | `2026-12-25` | Sets exact due date |
| **Time** | `5pm`, `14:30`, `at 9:15 am` | Sets due time (defaults to today if no date is specified) |
| **Priority** | `!`, `!!`, `!!!` | Sets priority level 1 (low/blue), 2 (medium/amber), or 3 (high/red) |
| **Tags** | `#work`, `#health` | Adds clickable category tags |

## Keyboard Shortcuts

* `n` — Focus the new task input
* `/` — Focus the search bar
* `Enter` — Save new task, subtask, or inline edit
* `Esc` — Cancel inline editing
* `Double-click` — Edit an existing task inline

## Getting Started

* **Use Online:** Open the **[Live App](https://closedlinks.github.io/<your-repo-name>/)** in any browser. Your tasks are saved locally in your browser storage.
* **Run Offline:** Download `index.html` and open it directly in any modern web browser—no installation, server, or internet connection required.
