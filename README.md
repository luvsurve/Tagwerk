# Tagwerk: your daily planner

A personal planner for tasks, schedule, hours, focus and projects. It runs entirely in your browser and works offline.

- **On this computer:** double-click **Tagwerk.html** to open it in Chrome or Edge.
- **As an installed app and on your phone:** open it from GitHub Pages (see below), then install it.

## What's inside

- **Today**: your main focus for the day, this week's goals, upcoming deadlines, tasks (top priority first) with optional steps, habits, and a schedule that puts planned blocks next to the time you actually tracked.
  - Click the timeline to plan a block, or drag a task onto it.
  - Drag a block to move it. Drag its bottom edge to change its length.
  - The play button on a block starts the focus timer (if the block is linked to a task) or the time tracker.
  - At the end of the day there's a notes and review area (energy 1–5, what went well, what to do differently).
- **Week**: up to three goals for the week, tasks for each day, and milestones on the day they're due. Drag tasks between days, or from the Someday list onto a day.
- **Projects**: things with a deadline, like a thesis submission.
  - Each project has a countdown, milestones, its own task list, progress and notes.
  - Add a task to a project from any "Add task" box with `+name`.
  - Deadlines and milestones due in the next two weeks show on Today.
- **Weekly review**: a guided review in five steps: look back, reflect, clear what's left, plan next week, finish. Open it from the Week view. On Saturdays, Sundays and Mondays, Today shows a reminder until it's done.
- **Hours**: weekly hours per category with optional targets, manual entries, and **Export week as CSV**.
- **Monthly timesheet**: in Hours, click **Monthly timesheet** to get a printable German/English Stundenzettel.
  - It has one row per working day (start, end, break, hours), the monthly total, the difference from your contracted hours, and signature lines.
  - Choose "Save as PDF" in the print window to get a PDF.
- **Focus timer and time tracker (right panel)**: Pomodoro sessions that count toward a task, and a start/stop tracker for everything else. Below them you'll see the current or next planned block, with a Start button.
- **Reminders**: a message and chime before each planned block (5 minutes before by default). You can change this in Settings.
- **Habits** and **Stats**: 3-week habit grid with streaks, and charts of tracked hours and focus sessions.

## Quick-add codes

Type these in any "Add task" box:

| Code | Meaning |
|---|---|
| `#thesis` | category (the start of the name is enough, e.g. `#job`) |
| `+thesis` | project (the start of the name is enough) |
| `~3` | estimate of 3 pomodoros |
| `!` | top priority |
| `@tomorrow`, `@fri`, `@24.11`, `@someday` | date |

Example: `Draft evaluation chapter +thesis ~4 ! @mon`

## Keyboard

`N` new task, `P` start/pause the timer, `T` today, `←` `→` previous/next day or week, `1`–`7` switch views.

## Use it as an app (GitHub Pages)

1. On GitHub, open the repository, then **Settings → Pages**.
2. Under "Build and deployment", set **Source** to "Deploy from a branch". Choose the branch **main** and the folder **/ (root)**, then click **Save**.
3. After a minute or two, Tagwerk is available at **https://luvsurve.github.io/Tagwerk/**.
4. Install it:
   - **Windows (Chrome or Edge):** open the address and click the install icon in the address bar, or use **Settings → Install as an app** in Tagwerk. It then has its own window and Start menu entry.
   - **Android (Chrome):** open the menu and choose **Install app** or **Add to Home screen**.
   - **iPhone (Safari):** tap **Share**, then **Add to Home Screen**.

The installed app works offline. After you push a new version to GitHub, it updates itself the next time you open it twice.

Each address keeps its own data. The copy opened from the file and the copy at the GitHub Pages address don't see each other's tasks unless you turn on sync (below), or move your data once with **Export backup** and **Restore from backup**.

## Sync between laptop and phone

Sync goes through a **secret gist** on your GitHub account. Tagwerk encrypts all data in the browser with a passphrase you choose (AES-GCM 256) before uploading it, so the gist only contains unreadable text.

1. Create a token at **github.com → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token**. Tick only the **gist** permission and pick an expiry date. The link in Tagwerk's Settings opens this page with the right permission already ticked.
2. In Tagwerk, open **Settings → Sync between devices**. Paste the token, choose a passphrase of at least 8 characters, and click **Turn on sync**.
3. Do the same on your other devices, with a token from the same GitHub account and the **same passphrase**.
   - A device that has no tasks yet takes over the synced data.
   - A device that already has data merges it with the synced data.

How sync behaves:

- Changes sync a few seconds after you make them, when you switch back to Tagwerk, and every 5 minutes. **Sync now** forces a sync.
- If the same thing was changed on two devices, both changes are kept where possible: new tasks from both sides, habit ticks from both sides, and deletes. Only a direct clash on the same field picks the newer side.
- The focus timer stays separate on each device. The time tracker is shared.
- The token and passphrase are stored only in that browser, never in the repository or the gist.
- If you forget the passphrase, the synced copy can't be opened, but each device keeps its own data.
- When the token expires, Tagwerk shows "Sync problem". Create a new token, turn sync off and on again on that device, and use the same passphrase.

## Your data

- Data is saved automatically in the browser's storage. Clearing site data would erase it, so keep a backup or use sync.
- **Settings → Link a backup file** writes every change to a JSON file you choose, for example `tagwerk-data.json` in this folder. That file is listed in `.gitignore`, so it never goes to GitHub. When you reopen the browser, click **Reconnect backup** once (bottom-left) to allow writing again.
- **Export backup** and **Restore from backup** work in any browser.
- Updating to a new version keeps your data.

## Files

| File | Purpose |
|---|---|
| `Tagwerk.html` | the whole app |
| `index.html` | forwards the GitHub Pages address to the app |
| `manifest.webmanifest`, `sw.js`, `icons/` | make it installable and available offline |

## Changelog

**1.3**
- Installable app with offline support when opened from GitHub Pages.
- Encrypted sync between devices through a secret GitHub gist, with merging of changes from both sides.

**1.2**
- Projects with deadlines, countdowns, milestones, progress, notes and their own task lists.
- `+project` in quick-add, and a project field on tasks.
- Deadlines on Today, milestones in the Week view, and upcoming deadlines in the weekly review.
- Projects is now the third view, so Hours, Habits, Stats and Settings moved to keys `4`–`7`.

**1.1**
- Timeline blocks can be moved and resized by dragging, and started with one click.
- Reminders before planned blocks.
- Steps (subtasks) for tasks, including repeating tasks.
- Weekly review and weekly goals.
- Printable monthly timesheet (Stundenzettel) and monthly CSV export.

**1.0**
- Today, Week, Hours, Habits, Stats, focus timer, time tracker, repeating tasks, backup file.
