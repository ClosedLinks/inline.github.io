<div align="center">

<img src="icon-192.png" width="96" alt="Inline logo">

# Inline

### Type it once. It plans itself.

A minimalist, one-line to-do app that understands plain English, schedules your tasks into free slots, and pushes them straight to your calendar.

![Zero dependencies](https://img.shields.io/badge/dependencies-zero-4f46e5?style=for-the-badge)
![Single file](https://img.shields.io/badge/single-HTML%20file-1c1c1a?style=for-the-badge)
![Works offline](https://img.shields.io/badge/works-offline-f59e0b?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

**[Open Inline — Live Website](https://closedlinks.github.io/inline.github.io/)** · **[Report a bug](../../issues)** · **[Request a feature](../../issues)**

</div>

---

## The idea

Most to-do apps make you fill in forms: title, date, time, priority, tag, reminder. **Inline has one box.** You write like you think, and it figures out the rest.

```
 ┌──────────────────────────────────────────────────────────────┐
 │  Maths revision tomorrow 2pm 1h30m !2 #exams                 │
 └──────────────────────────────────────────────────────────────┘
        ↓
   ✓ Task      Maths revision
   ✓ Date      Sat, 12 Dec
   ✓ Time      2:00 PM – 3:30 PM
   ✓ Length    1h 30m
   ✓ Priority  2 (amber)
   ✓ Tag       #exams
```

Press **Enter**. Done.

---

## Features

| | |
|---|---|
| **Natural-language input** | Dates, times, durations, priorities and tags are read straight from your sentence. |
| **Auto-schedule** | Give a task a length with no time and Inline finds the first free slot between 9:00 and 18:00, skipping anything already booked. |
| **Calendar-ready** | One tap opens a pre-filled event in Google Calendar or Outlook, with the correct start and end time. Or export everything as an `.ics` file. |
| **Week strip** | A rolling 7-day view with dots on busy days. Use the arrows to browse weeks ahead. |
| **Far-future dates** | Write `24 oct`, `oct 24 2027` or `5/1` and it just works. |
| **12h / 24h clock** | Switch time format with one button. Your choice is remembered. |
| **Subtasks and notes** | Break big tasks down, and keep details inside the task. |
| **Filters, tags and search** | All, Open, Today, Upcoming, Done, plus `#tag` chips and instant search. |
| **Drag to reorder** | Grab a task and drop it where you want it. |
| **Undo** | Deleted something by accident? One tap brings it back. |
| **Dark and light mode** | Follows your system, or switch it by hand. |
| **Offline support** | Use Inline offline through your browser. Your data stays on your device. |

---

## Quick-add cheat sheet

Combine any of these in a single line, in any order.

| Write this | You get |
|---|---|
| `today`, `tomorrow`, `tmr` | The matching date |
| `friday`, `next mon` | The next such weekday |
| `in 3 days`, `in 2 weeks` | A relative date |
| `24 oct`, `24th october`, `oct 24 2027`, `5/1` | An exact date (a year is optional) |
| `5pm`, `at 5:30pm`, `17:30` | A start time |
| `30m`, `45 min`, `2h`, `1h30m`, `for 2 hours` | A duration |
| `!`, `!!`, `!!!` or `!1`, `!2`, `!3` | Priority (blue, amber, red) |
| `#school`, `#gym` | A tag |

**Examples**

```
Dentist friday 4pm 45m !2 #health
Write essay 2h                     → auto-scheduled into the next free slot
Submit form 24 oct 9am !3
Call mom tonight 8pm
```

**Keyboard:** `n` new task · `/` search · double-click to edit · drag to reorder

---

## Run it

**[Launch Inline in your browser](https://closedlinks.github.io/inline.github.io/)** — no installation required.

To run it locally, there is no build step.

```bash
git clone https://github.com/closedlinks/inline.github.io.git
cd inline.github.io
```

Then open `index.html` in any browser. That is the whole setup.

### Host it free with GitHub Pages

1. Push the files to your repository.
2. Go to **Settings → Pages**.
3. Under *Source*, choose your `main` branch and the `/ (root)` folder, then save.
4. Your app goes live at `https://closedlinks.github.io/inline.github.io/`.

---

## Project structure

```
.
├── index.html            The entire app: HTML, CSS and JavaScript
├── manifest.json         PWA metadata (name, colours, icons)
├── sw.js                 Service worker for offline use
├── icon-192.png          App icon
├── icon-512.png          App icon, large
└── icon-maskable-512.png Maskable web app icon
```

---

## Under the hood

- **Pure vanilla JavaScript.** No framework, no bundler, no dependencies.
- **Your data stays with you.** Tasks are saved in your browser's `localStorage`. Nothing is sent to a server.
- **A small hand-written parser** turns sentences into structured tasks.
- **A slot-finding scheduler** places tasks in free gaps in 15-minute steps.
- **Calendar links** use Google's and Outlook's pre-fill URLs. The `.ics` export follows the standard iCalendar format.

---

## Roadmap

- [ ] Recurring tasks (`every monday`)
- [ ] Live two-way calendar sync
- [ ] Reminders and notifications
- [ ] Cloud sync between devices
- [ ] Import and export as JSON
- [ ] Custom working hours for auto-schedule

Ideas welcome. Open an issue.

---

## Contributing

1. Fork the repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Commit your changes: `git commit -m "Add my idea"`
4. Push the branch and open a pull request

---

## License

Released under the [MIT License](LICENSE). Use it, change it, make it yours.

<div align="center">

If Inline saved you some clicks, leave a star to say thanks.

</div>
