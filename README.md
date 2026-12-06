# Tagwerk: your daily planner

A personal planner for tasks, schedule, hours, focus and projects. It runs entirely in your browser and works offline.

![Tagwerk's Today view: tasks with steps and a running focus session, the day's schedule next to the time actually tracked, and the focus timer](docs/screenshots/today.png)

- **On this computer:** double-click **Tagwerk.html** to open it in Chrome or Edge.
- **As an installed app and on your phone:** open it from GitHub Pages (see below), then install it.
- **Your own copy:** fork it or download it, see [Get your own copy](#get-your-own-copy).

## Screenshots

The screenshots show made-up demo data.

<table>
<tr>
<td width="50%"><img src="docs/screenshots/month.png" alt="Month view: focus, goals, deadlines and a calendar with tasks on each day"><br><b>Month</b>: focus and goals for the month, deadlines, and a calendar to drag tasks around.</td>
<td width="50%"><img src="docs/screenshots/week.png" alt="Week view with weekly goals and tasks spread across the days"><br><b>Week</b>: month and week goals, tasks for each day, and milestones on their due date.</td>
</tr>
<tr>
<td><img src="docs/screenshots/project.png" alt="Project page with a countdown, tasks, milestones and notes"><br><b>Project</b>: countdown to the deadline, milestones, its own tasks and notes.</td>
<td><img src="docs/screenshots/projects.png" alt="Projects overview sorted by deadline"><br><b>Projects</b>: every project with its countdown and progress.</td>
</tr>
<tr>
<td><img src="docs/screenshots/hours.png" alt="Hours view with weekly hours per category against targets"><br><b>Hours</b>: weekly hours per category against your targets, and every entry.</td>
<td><img src="docs/screenshots/stats.png" alt="Stats with tracked hours per day and focus sessions per day"><br><b>Stats</b>: tracked hours per day by category, and focus sessions against your daily goal.</td>
</tr>
<tr>
<td><img src="docs/screenshots/review.png" alt="Weekly review in five steps"><br><b>Weekly review</b>: look back, reflect, clear what's left, plan next week.</td>
<td><img src="docs/screenshots/timesheet.png" alt="Printable monthly timesheet in German and English"><br><b>Monthly timesheet</b>: a printable Stundenzettel with breaks, totals and signature lines.</td>
</tr>
<tr>
<td><img src="docs/screenshots/dark.png" alt="Today view in dark mode"><br><b>Dark mode</b>: follows your system setting, or choose it in Settings.</td>
<td></td>
</tr>
</table>

<p>
<img src="docs/screenshots/phone-today.png" width="260" alt="Tagwerk on a phone: focus timer and time tracker">
&nbsp;&nbsp;
<img src="docs/screenshots/phone-tasks.png" width="260" alt="Tagwerk on a phone: week goals, deadlines and tasks">
</p>

<b>On a phone</b>: install it from GitHub Pages and keep it in step with your laptop through sync.

## What's inside

- **Today**: your main focus for the day, this week's goals, upcoming deadlines, tasks (top priority first) with optional steps, habits, and a schedule that puts planned blocks next to the time you actually tracked.
  - Click the timeline to plan a block, or drag a task onto it.
  - Drag a block to move it. Drag its bottom edge to change its length.
  - The play button on a block starts the focus timer (if the block is linked to a task) or the time tracker.
  - At the end of the day there's a notes and review area (energy 1–5, what went well, what to do differently).
- **Week**: up to three goals for the week, tasks for each day, and milestones on the day they're due. Drag tasks between days, or from the Someday list onto a day.
- **Month**: plan the month as a whole.
  - Set a focus and up to three goals for the month. The goals also show in the Week view and the weekly review.
  - A calendar shows each day's tasks, deadlines and tracked hours. Drag tasks between days, or from "Not scheduled yet" onto a day. Use the + on a day to add a task there.
  - "This month so far" shows tasks done, hours tracked compared with last month, focus sessions, habits and the month's deadlines.
  - At the end of the month, a look-back section shows hours by category and has space for highlights and what to change. Today reminds you to plan at the start of a month and to look back at the end.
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

`N` new task, `P` start/pause the timer, `T` today, `M` this month, `←` `→` previous/next day, week or month, `1`–`8` switch views.

## Get your own copy

Tagwerk has no server and no sign-up. Everything you enter is stored in your own browser, so nobody else, including the author of this repository, can see your data.

**Try it right away.** Open **https://luvsurve.github.io/Tagwerk/**. Your tasks and hours stay in your browser and are never sent to GitHub.

**Fork it.** This is the best option for daily use: you get your own copy at your own web address, and it only changes when you decide.

1. Sign in to GitHub, click **Fork** at the top of this repository's page, then **Create fork**. You now have `your-username/Tagwerk`.
2. In your fork, turn on GitHub Pages as described in [Use it as an app](#use-it-as-an-app-github-pages). Your copy is then at `https://your-username.github.io/Tagwerk/`.
3. When this repository gets new features, open your fork on GitHub and click **Sync fork**, then **Update branch**.

**Run it from your computer.** Clone the repository, or click **Code → Download ZIP** and unzip it:

```
git clone https://github.com/luvsurve/Tagwerk.git
```

Then double-click `Tagwerk.html`. There is nothing to install or build. Everything works when it's opened as a file, except installing it as an app and the offline cache, which need a web address such as GitHub Pages.

**Make it yours.**

- Rename, recolour or add categories in **Settings → Categories**. The starting categories (Thesis, HiWi, Job search, Study, Personal, Admin) come from the author's own use.
- To change what a fresh copy starts with, edit `DEFAULT_CATS` and `DEF_SETTINGS` near the top of the script in `Tagwerk.html`. This only affects browsers that haven't used Tagwerk yet.
- Sync uses your own GitHub token and creates a secret gist on your own account. Your data never goes anywhere near the original repository.

Found a bug or have an idea? Open an issue in this repository.

## Use it as an app (GitHub Pages)

These steps work for this repository and for any fork.

1. On GitHub, open the repository, then **Settings → Pages**. This is the repository's Settings tab, not your account settings.
2. Under "Build and deployment", set **Source** to "Deploy from a branch". Choose the branch **main** and the folder **/ (root)**, then click **Save**.
3. After a minute or two, Tagwerk is available at `https://your-username.github.io/Tagwerk/`. For this repository, that's **https://luvsurve.github.io/Tagwerk/**.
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
| `docs/screenshots/` | the images in this README |

## Changelog

**1.4**
- Month view for monthly planning: focus, goals, a calendar with tasks, deadlines and tracked hours, drag-and-drop scheduling, and a look-back at the end of the month.
- Month goals appear in the Week view and the weekly review.
- Reminders on Today to plan a new month and to look back on the old one.
- Month is now the third view, so Projects, Hours, Habits, Stats and Settings moved to keys `4`–`8`.

**1.3.1**
- Linking a backup file checks what's already in it, and a copy with no data never overwrites a backup file that has data.
- Restoring an empty backup asks first, and a restore tells you what it loaded.
- Better phone layout for tasks and deadlines.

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
