# Tagwerk: your daily planner

Double-click **Tagwerk.html** to open it in Chrome or Edge. It works offline and needs no install or internet connection. Pin the tab, or bookmark it.

## What's inside

- **Today**: your main focus for the day, this week's goals, tasks (top priority first) with optional steps, habits, and a schedule that puts planned blocks next to the time you actually tracked.
  - Click the timeline to plan a block, or drag a task onto it.
  - Drag a block to move it. Drag its bottom edge to make it longer or shorter (15-minute steps).
  - The play button on a block starts the focus timer if the block is linked to a task, or the time tracker if it isn't.
  - At the end of the day there's a notes and review area (energy 1–5, what went well, what to do differently).
- **Week**: up to three goals for the week, and tasks for each day. Drag tasks between days, or from the Someday list onto a day.
- **Weekly review**: a guided review in five steps: look back, reflect, clear what's left, plan next week, finish. Open it from the Week view. On Saturdays, Sundays and Mondays, Today shows a reminder until it's done.
- **Hours**: weekly hours per category with optional targets (for example 20h for HiWi), plus manual entries, editing and **Export week as CSV**.
- **Monthly timesheet**: in Hours, click **Monthly timesheet** to get a printable German/English Stundenzettel. It has one row per working day (start, end, break, hours), the monthly total, the difference from your contracted hours, and signature lines. Choose "Save as PDF" in the print window to get a PDF. The same data can also be exported as CSV.
- **Focus timer (right panel)**: Pomodoro with focus, short break and long break. Pick the task you're working on. Each finished session counts toward that task's estimate and is logged to Hours.
- **Time tracker (right panel)**: start/stop timer for anything that isn't a Pomodoro. Below it you'll see the current or next planned block, with a Start button.
- **Reminders**: a message and chime before each planned block (5 minutes before by default), with a Start button. You can change this in Settings.
- **Steps (subtasks)**: open a task and add steps, or click the "2/5 steps" count in the task list to tick them off directly. Repeating tasks get a fresh copy of their steps each time.
- **Habits** and **Stats**: 3-week habit grid with streaks, and charts of tracked hours and focus sessions.

## Quick-add codes

Type these in any "Add task" box:

| Code | Meaning |
|---|---|
| `#thesis` | category (the start of the name is enough, e.g. `#job`) |
| `~3` | estimate of 3 pomodoros |
| `!` | top priority |
| `@tomorrow`, `@fri`, `@24.11`, `@someday` | date |

Example: `Draft evaluation chapter #thesis ~4 ! @mon`

## Keyboard

`N` new task, `P` start/pause the timer, `T` today, `←` `→` previous/next day or week, `1`–`6` switch views.

## Your data

Data is saved automatically in the browser's storage, so use the same browser each time. Clearing site data would erase it, so go to **Settings → Link a backup file** and pick a file such as `tagwerk-data.json` in this folder. After that, every change is also written to that file. When you reopen the browser, click **Reconnect backup** once (bottom-left) to allow writing again. **Export backup** and **Restore from backup** work in any browser.

Updating to a new version keeps your data. Just replace `Tagwerk.html` and open it in the same browser.

## Changelog

**1.1**
- Timeline blocks can be moved and resized by dragging, and started with one click.
- Reminders before planned blocks.
- Steps (subtasks) for tasks, including repeating tasks.
- Weekly review and weekly goals.
- Printable monthly timesheet (Stundenzettel) and monthly CSV export.

**1.0**
- Today, Week, Hours, Habits, Stats, focus timer, time tracker, repeating tasks, backup file.
