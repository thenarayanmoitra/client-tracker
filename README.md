# Tracker

One self contained HTML file. No build step, no framework, no dependencies beyond Google Fonts. Drop it into the Netlify site folder and it deploys like any other page. Open it in any browser and it works offline after first load.

This file is the single source of truth. If an older copy is floating around from an earlier download, replace it with this one.

## What changed in this version (v16)

**A new look.** The whole app now uses the Ledger design: warm paper, white cards without borders, one ink summary card per screen, and colour that only means something. Green is done, rust is late, butter is due soon or in progress, blue is hours and time. Settings → Appearance has a second scheme, Harbour, and dark mode still works with both. Full list in CHANGELOG.md.

**Plan the whole year.** The Calendar's bar reads Year, Quarter, Month, Week. Set year goals, quarter goals under them, monthly subgoals under those, and weekly tasks at the bottom. Each level links to the one above, and progress rolls up. Month and Week still show the calendar and your tasks, with that month's subgoals or that week's tasks on top. Daily tasks stay on the Board.

**Projects for many projects.** A stage on each project (Planning, Active, On hold), a stage filter, a By client view, and a Goals card on each project that lists every goal linked to it.

**Notes with tags and groups.** Make your own groups (Ideas, Prompts, anything), drag notes between them, and tag notes. The tag bar and search filter by tag.

**Your data (v16).** No existing key changed: tested on a seeded v15 board, all 26 keys stayed byte for byte the same. Goals live under a new key, `pn_tb2_goals`, and merge across devices goal by goal (tombstones `gl:`+id). Notes gain two optional fields (`group`, `tags`), projects gain one (`stage`), and note groups live in `X.noteGroups`. Older builds keep all of these. Update every device: an older build drops goals from the cloud copy when it writes, and any v16 device puts them back on its next sync. Before v16 first runs it keeps one untouched local copy and, on its first sync, one untouched cloud copy (Settings, Earlier copies, Before v16). The colour scheme is per device, under `pn_tb2_scheme`.

## v15

**Posts ready is yours to arrange.** The strip on the Board no longer depends on a task carrying the date. Add client, at the right of the strip's heading, lists every client that is not on it yet, with New client at the bottom. Tap any card to change it: +3 days, +1 week, +2 weeks, End of month, a date, or type how many days of posts are ready counting from today. The same sheet has Take off Posts ready, which removes the card only. The client, its tasks and its date are kept, so adding it again brings the date back. Every change has an Undo.

A date set on the strip is the client's date. If one of the client's tasks was carrying the date, that task follows, so a card on the Board never disagrees with the strip, and a date set on a task still reaches the strip. The Calendar marks a client's own date as well.

**Three days left is a warning.** When a client has three days of posts left or fewer, or has run out, the Board shows a notice above the strip: "Pratim, start creating posts now. You are behind the schedule." with each client and what is left. The card turns red and says Start creating now, the client's sheet repeats the line, and a pop-up says it once a day on each device, and again the moment another client slips under the line (with a browser notification where those are allowed). The name comes from Settings.

**A repeating task's checklist starts clean every time.** Completing an occurrence clears the ticks, for every repeating task. The old per-task switch, Reset checklist when it repeats, and the menu item Complete and reset checklist are gone because this is now always the case. The finished occurrence still shows what it was finished with, 5/5 for example, and marking it as not done (or Undo) puts the ticks back. Ticks left over from an occurrence finished before this version are cleared the first time v15 opens.

**Your data.** No storage key changed and nothing is deleted. A client on the strip gains up to two fields (`ready`, `readyOff`), a repeating task you tick gains one (`ckAt`), and a completion of a task with a checklist gains one (`ck`). Every other record saves byte for byte as before. Clearing leftover ticks does not change a task's edit time, so it can never override a newer edit made on another device. As with every version, the app keeps one untouched copy from just before v15 first ran, on the device and in the cloud on the first sync, listed with the other copies as Before v15. Which clients the pop-up has already flagged today is kept per device under `pn_tb2_rdyflag`.

## v14

**The clock starts again every month.** The time on a card or a row now counts the calendar month you are in. On the 1st it goes back to nothing, so the number you see is always what you gave that task this month. Nothing is deleted. Every earlier month stays in the log on Progress, task by task and client by client, and the task sheet has a This month and All time switch above its stretches.

The Board has one new line above its columns: the month so far, with the total and each client's hours beside it. Tap a client to see only that client's tasks, tap the total to open the full log on Progress. The client filter's menu shows the same hours. Estimates against actual still use a task's whole history, since an estimate is for the task and not for the month.

**The navigation is on top.** The sidebar is gone. On a computer the sections (Board, Calendar, Projects, Notes, Progress, Away) sit in one bar across the top with search, Focus, Settings and New task, and the page uses the full width, up to 1480 px. Drag a tab sideways to reorder it, or press 1 to 6. Projects is a tab like the others, so the list of projects that lived in the sidebar is now the Projects page. The saved or syncing dot is on the Settings button, and on a wide screen the words sit beside search. A phone keeps its tab bar at the bottom, in reach of the thumb.

**Hide for now.** Any open task can be set aside. It keeps its date, its client and everything in it, and it leaves the Board, the Calendar, the count in the bar, the banner and the overdue notice until you bring it back. Four ways to hide one: the eye on a card (it appears when you point at the card), Hide for now in a row's menu or the task sheet's menu, or Select, pick several, Hide.

When anything is hidden the Board and the Calendar show a small button, for example 2 hidden. Tap it, or press H, and the hidden tasks come back faint with a dashed edge, each with an eye to bring it back for good. Every visit starts with them out of sight again. Search always finds them and marks them Hidden.

Three things happen by themselves so nothing runs unseen: hiding a task that is In progress stops its clock and moves it to To do, starting a hidden task brings it back, and so does completing it. Reminders you set on a hidden task still fire. A hidden repeating task stays hidden on every date until you bring it back.

The old Hide in the Select bar, which removed tasks from every list for good, is now called Archive, so the two are not confused.

**Smaller fixes.** The line above the page title on a phone no longer wraps and gets cut mid-phrase. The top bar is slimmer than the old one, so there is a little more height as well as width. Each tab's tooltip gives its number key.

**Your data.** No storage key changed and nothing is converted. Only a task you hide stores one new field, so every other task saves byte for byte as before, and an older copy of the app still opens the board (it shows hidden tasks as normal ones). As with every version, the app keeps one untouched copy from just before v14 first ran, listed with the other copies as Before v14.

## v13

**The look is the red pen brand now.** Nothing about how the app works has changed, and no data is touched. Only the styling moved, to match the brand guidelines of November 2026.

- A white page, charcoal type and hairline rules. Every colour in the interface is one of the eleven in the guidelines, in light and in dark mode. The only exceptions are your own client and label colours, soft shadows under things that float, and the dimmed backdrop behind a sheet. Dark mode is the brand's dark band turned into a page.
- Newsreader for titles and big numbers, Google Sans Flex for everything else, Caveat for the one handwritten note. All three load from Google Fonts.
- One corner radius, 4 px, on every card, button, chip, field and sheet. No gradients, no glows and no coloured card edges. Shadows are left only on things that float, such as sheets, menus and the tab bar.
- Red is the pen. It is the main button on a screen, links, and whatever is late. A screen carries at most three pen marks: the underline under your name in the Board's title, the highlighter behind the overdue notice, and the handwritten Up next note.
- Statuses and priorities read by words and position. P1 is red, P2 is ink and P3 is grey. Ticks are square boxes that fill with ink. In the week chart, days that met the goal are ink, the rest are grey and today is red.
- Client colours stay as you picked them, as small dots. The coloured edge on cards and time blocks is gone.
- The banner's landscape and the forest in Focus are gone. The banner is the day set as a title, and Focus, the karma card, the Away banner and the toast are the dark band.
- A new icon: a tick with the pen underline on an ink tile.
- Your data is untouched. The only script changes are drawings, colours and wording. As with every version before it, the app keeps one untouched copy of the board from just before v13 first ran, on the device when the board is small enough and in the cloud on the first sync, listed with the other copies as Before v13. A board made in v12 opens in v13 byte for byte the same, and a board saved by v13 opens in v12 the same way.

## v12

**The Calendar is fixed.** v11 gave the meeting cards a name the month calendar already used, which squeezed the month into a narrow strip with its dots spilling over. The meeting cards have their own name now, and the running-time chip on cards, hit the same way, is back to normal too. The Calendar now always opens on today, in Month and Week alike.

**Projects work like a task's checklist.** Each project has a checklist, nested four levels deep: Return adds a step, Tab indents, Backspace on an empty step outdents or removes it, Alt and the arrows move a step, and pasting a list adds every line. Tick steps off, fold a step's sub-steps away, hide ticked ones, and give any step a priority (p1 to p4 as you type, or from its menu) and a date. Any step goes onto the board by dragging it onto To do or In progress, or with its arrow. It becomes a task with the project's client, the step's priority and date, and its sub-steps as the task's checklist. Drag any task from To do, In progress or Done back into the checklist (on the project page, or onto a project in the Board's Projects column) and it becomes a step again, its own checklist turned back into sub-steps. Its description, labels, comments and logged time are kept with it and return when it goes back on the board.

**Launch dates count down.** A project's date is its launch date. The sidebar shows the days left beside each project, coloured as it nears (two weeks, a week, three days). The project page has a large countdown you can tap to change, project cards show it, the Board's Projects column shows it per project, and the Board banner flags the next launch within two weeks.

**Your order.** Drag projects in the sidebar, or drag a project card by its handle (press and hold on a phone), to set their order; the Board's Projects column follows it. Every project's menu also has Move up and Move down, and Duplicate as a template, which copies the checklist unticked.

**New project is laid out like New task.** Name, brief, client and launch date as chips, and the first checklist with the same keys.

**Your data (v12).** No storage key changed. Checklist steps are the project's existing items with three more fields (`depth`, `done`, `due`), and a step that was a task keeps that task under `keep`. A v11 device still syncs projects but shows every step as a flat list. Before v12 first runs it keeps one untouched local copy and, on its first sync, one untouched cloud copy (Settings, Earlier copies, Before v12).

## v11

**Life is gone, Projects take its place.** The Life tab, its sidebar section (Overview, Weight, Workouts, Journal), its editors and its Settings section are removed. Nothing is deleted: the entries stay stored, synced and in every backup, so an older copy can still show them.

**Projects.** The sidebar's Projects section lists every live project, with All projects at the top and New project at the bottom. On a phone, Projects is a tab. A project belongs to a client and has a name, an optional due date and notes. Its tasks wait in the project until you are ready: on the Board a Projects column sits left of To do, grouped by project (or narrowed to one), and you drag a task onto To do or In progress, or tap its arrow. It becomes an ordinary task with the project's client and its priority, no date (so it shows on today's board), and a purple chip naming its project. Undo puts it back. Each project also has its own page: Waiting, To do, In progress and Done side by side, an add box (p1 to p4 set priority), Edit, Export, Archive and Delete. The Board toolbar can hide the Projects column. Search finds projects and their waiting tasks.

**Export tasks.** On the Board toolbar, on each project, on Projects, and in Settings, Your data. Pick the board as shown, open tasks, done tasks, everything, one client or one project. Download a spreadsheet (CSV, now with Status, Project and Completed columns) or a plain checklist grouped by status, or copy either.

**Recurring meetings.** Settings, Recurring meetings: name, client, start time, length, weekly on any days (every 1 to 4 weeks), monthly (same date, or say the last Tuesday), or just once, an optional end date, a call link, notes, and a pop-up from the start to 30 minutes before. The Board gets a Meetings today strip: upcoming first, On now with a pulse, In 25m, Finished, and Join when there is a link. The banner gets a chip for the next one. Tap a meeting to see it, skip today, or edit it. The pop-up comes before each meeting while the board is open (with a notification where the browser allows), and once each morning a pop-up lists the day's meetings (it can be switched off). The Calendar's day panel lists meetings too.

**Your data (v11).** No existing storage key changed. Projects live under a new key, `pn_tb2_projects`, and merge across devices project by project like notes (tombstones `pj:`+id). Meetings use the `meetings` list every build since v5 already carries, so a device still on v10 keeps them. Tasks gain one field, `project`, which older builds keep. Update every device: an older build drops projects from the cloud copy when it writes, and any v11 device puts them back on its next sync. Before v11 first runs it keeps one untouched local copy and, on its first sync, one untouched cloud copy (Settings, Earlier copies, Before v11).

## v10


**Post ready till.** A new option on every task, next to Today, Time, P1, the client, Repeat and Reminder, and in quick add. Pick the last date your posts are prepared up to, or tap +3 days, +1 week, +2 weeks or End of month to add to what is already ready. The date shows on the card and the row. The Board gets a Posts ready strip with one card per client: how many days ahead you are, and the date, turning gold, orange and red as the runway shortens. Tap a card to update it. The Calendar marks the date with a gold line and names the client in the day panel. On a repeating task the date stays with the series, and it is in the CSV export.

**Time can be fixed at any time.** Tap the clock on any card or row, any stretch in a task, or any task in the monthly log on Progress, and every stretch opens for editing: date, from, to and how long, with +15m and -15m. An end earlier than the start means it ran past midnight. Set the total brings a wrong total down by trimming the longest stretches first, or logs the difference as its own stretch when it goes up. Add time logs a stretch by hand, and Add time on Progress picks the task first. A running clock can be stopped at the right time: set a To time and the task leaves In progress. Stretches of a deleted task can still be edited. Every change is applied as you make it, written to the task's Activity, offered back with Undo, and merges across devices like any other record. Progress can filter the month by client.

A clock left running overnight is how most wrong totals start, so the Board now warns when one has run for eight hours or more, with a Fix it button.

**The look stays green.** v10 keeps the look of v9: the same colours, the landscape banner, the forest in Focus, and Urbanist for headings. The new parts are drawn to match it. The sidebar now says whether everything is saved, and the browser's confirm boxes and most of its prompts are replaced by the app's own dialogs. Two dark mode faults are fixed: sheets and the phone tab bar used to stay white.

**Motion.** Everything lands on a real spring. Between redraws the page is measured first, so a task you complete flies to Done, reordered rows glide, removed ones fade where they stood and new ones grow in. Ticks draw themselves and throw sparks in the client's colour. Sheets rise on a spring and the page settles back behind them on a phone. Pull a sheet down from the top of its content to dismiss it, with a flick if you like. Everything stays still for anyone with reduced motion turned on.

**Sound.** 24 sounds made on the device, from a wooden pluck, a glass bell and a breath of filtered noise, in one key so any two sit well together: tabs each have their own note, a checklist climbs as you tick, drags pick up and set down, sheets open and close, and goals ring. Settings has Off, Soft, Medium and Full. Volume is per device. A phone's silent switch mutes it. Phones also tick under your finger where the browser allows it.

**Phone.** The first task sits much higher on the Board. The sheet stays above the keyboard. The Board stays on the column you are working in; ticking a card used to send you back to To do.

**Your data (v10).** No existing storage key changed. The one new task field, `readyTill`, is carried by older builds untouched, so a device still on v9 keeps it. By-hand stretches read as ordinary stretches on v9. Before v10 first runs it keeps one untouched local copy of the board and, on its first sync, one untouched cloud copy (Settings, Earlier copies, Before v10). A stored value that will not parse is now set aside under `pn_tb2_corrupt_...` rather than overwritten, and the cloud copy fills the gap.

## v9

**Habits are gone.** The Habits tab, the habit strip on the Board, the New habit sheet and the Track as a habit option are all removed. Nothing is deleted: a task that was a habit stays in your data, kept off the Board as before. Search finds it, and its Repeat panel has a Kept off the board switch that turns it into an ordinary repeat.

**Six tabs, all in the phone tab bar.** Board, Calendar, Life, Notes, Progress and Away now all fit along the bottom on a phone, so there is no More button.

**More motion.** Sections below the fold rise in as you scroll to them. Moving between Life views slides toward the one you picked, and on a phone you can swipe sideways to move between them. Graph squares arrive in a wave, week by week. The weight line draws itself and its points land after it. Numbers count up, the weight rolls from the old reading to the new one when you log, and mood and workout strips grow into place. A soft check with a burst confirms every log (with a small vibration on a phone). The Board banner settles in line by line, months slide the way you swipe, sheets bring their contents up with them, streak flames flicker, and anything you tap gives a little under your finger.

**Phone first.** On a phone the Board has To do, In progress and Done pills above the columns: they follow your sideways scroll and jump to a column when tapped. The Life menu stays pinned under the top bar as you scroll. Charts are drawn at phone size so their labels stay readable, the weight card no longer runs off the screen, the Board filters fill their row, and inputs are large enough that the phone does not zoom in when you type.

**Look.** Each part of Life carries its colour: tinted icons in the sidebar and the Life menu, tinted quick-log tiles, a soft glow on each card, and a weight figure with a gentle colour wash. Month headings trail off in a fine line.

## v8

The board is no longer only a task board. It tracks your tasks, and now your weight, workouts and journal too, each in its own place.

**The Board is home.** The Today tab is gone, and the daily plan ritual (pick three, evening recap) with it. The banner with the date, the greeting, today's count and progress, karma, streak and First on your list now sits at the top of the Board, with quick add, the habit strip, the away notice and the overdue notice under it. On a phone the banner is shorter so the columns start sooner. A client filter sits in the Board toolbar as a single menu.

**Upcoming is part of the Calendar.** The Calendar has Month and Week at the top. Week is what Upcoming was: the week strip, all seven days, drag between days or onto a date.

**The Clients list in the sidebar is gone.** Clients still exist (every task keeps its client, the Board filters by them, Settings manages them). In their place the sidebar has a Life section.

**Life: weight, workouts and journal.** A new tab, kept apart from the Board. On a phone it is one tab with Overview, Weight, Workouts and Journal across the top.

- Overview. One tap to log weight, a workout or a journal entry. A GitHub style year graph of everything you log, filterable to workouts, journal or weight, with active days, current run, longest run and best day. Cards for weight (with the 30 day change and a sparkline), workouts this week (with the week's days), journal streak and mood. A feed of recent entries.
- Weight. Type today's weight and press Log. A trend chart with a seven day average and your goal line (1M, 3M, 1Y, All), changes over 7 and 30 days and since the start, progress toward the goal, and every weigh-in by month. kg or lb, switchable any time; weigh-ins are stored in kg so nothing drifts.
- Workouts. Each workout type has a format: time only, distance and time (with pace), or sets and reps (exercises, sets, reps, load, total lifted). Duration, effort, calories and notes on all of them. Minutes per week for twelve weeks, stacked by type, a week streak, and every workout by month.
- Journal. Formats are sets of prompts with or without a free page: Free write, Gratitude, Daily reflection and Morning check-in to start. Mood on every entry, a 30 day mood strip, a streak, word counts, search and a filter by format. Switching an entry's format never loses words; answers that do not fit move into the page.
- Everything is editable. Tap any entry to change or delete it (with undo). Closing an editor keeps what you wrote. Workout types (name, colour, format) and journal formats (name, colour, prompts, free page) are yours to add, change and remove (prompts can be reordered) in Settings, Life tracker, or straight from the editors. Entries keep their own prompts and type names, so editing a format or removing a type never rewrites the past.
- Search finds journal entries and workouts as well. Settings, Your data, exports the whole life log as CSV, and it is part of every backup.

**Progress has a GitHub style dashboard for tasks.** A full year of completed tasks, one square a day, with the last 12 months or any earlier year, active days, current and longest run, best day, where the work went by client and by weekday. It replaces the 18 week heatmap.

**Touches.** The brand reads Tracker. Graphs reveal left to right, charts draw themselves, numbers count up, and the Life tabs slide. In dark mode the drifting background glow is faint instead of pale, and the selected chip in quick add is readable.

**Your data (v8).** No existing storage key changed. Life entries live under a new key, `pn_tb2_life`, and merge across devices entry by entry like notes do: the newest edit wins and a deletion leaves a tombstone. Units, goal, workout types and journal formats live with your other settings. Before v8 first runs it keeps one untouched local copy of the board and, on its first sync, one untouched cloud copy (Settings, Earlier copies, Before v8). Update every device to this file. An older build still syncs tasks alongside it but drops life entries from the cloud copy when it writes; any v8 device puts them back on its next sync, because a side without life entries never removes them.

**Testing without touching the real board.** A copy opened from this computer (localhost) does not read from or write to the cloud unless the address ends in `?sync=1`. Any copy opened with `?nosync=1` stays off the cloud as well. Settings shows "Sync is off in this tab" when that is the case.

## Before v8

### v7

Two things you asked for, plus a round of smaller additions. No storage key changed and nothing is converted, so every board loads exactly as it was. Before this version first runs it keeps one untouched local copy of the board, and on its first sync one untouched copy of the cloud board (Settings, Earlier copies, Before v7). Update every device to this file; an older build still works alongside it, but it does not carry the time log on, so the time log only lives on devices running v7 until all of them are.

**The clock on In progress.** Drag a task to In progress on the Board (or set its status anywhere) and a clock starts for that task. Move it back to To do or complete it and the clock stops. Each stretch is kept, so a task that goes in and out of In progress three times adds the three stretches up. A small timer chip shows on the card and row while it runs and after, and the task sheet has a Time section with the total, the running stretch, every stretch so far (any of them can be removed) and a Start or Stop button. The monthly log is on Progress, Time spent: pick any month, see the total, the split by client and every task with its time, and export that month or the whole log as CSV from Progress or Settings. The log syncs with the board and is part of every backup. A stretch under fifteen seconds (a drag in and straight back out) is not kept.

**Estimates that correct themselves.** The Focus timer logs time as well: a stretch opens when the timer runs on a task and closes when it pauses, ends, skips or the screen closes, and a task already on the clock is never counted twice. Every stretch also appears in the task's Activity list. A task with a duration shows estimated against actual in its Time section. Finished tasks with both a duration and logged time teach a correction factor per client (the median of actual over estimate, falling back to all tasks, kept between half and triple). With that, rows show your estimate and the corrected figure (45m → 1h), the Today load uses the corrected figure, the Duration panel in the task sheet suggests the corrected duration with a one tap Use button, and Progress, Time spent, shows the factors per client. Turn the correction off in Settings.

**Away, the time off planner.** A new tab. Pick the first and last day you are away and the page shows what to finish before you go (grouped by day, overdue first, with a progress bar that tracks what you tick off), what would be missed while away (with Before I go and After I am back buttons on each task, All before and All after for the lot, and Skip while away for repeats), and the week you are back. Today shows a banner in the two weeks before you leave. Away days count as vacation days, so streaks and overdue penalties pause on their own and the calendar and Upcoming mark them.

**Also new**

- Dark mode. Follows the system, with a manual override in Settings, Appearance. Per device.
- Compact rows. Settings, Appearance. About forty tasks on a desktop screen.
- Bulk select. Select on Today, Upcoming and the Board, tap tasks, then move their date, client, assignee or priority, complete them, or hide them, together. One undo covers the lot.
- Swipe on a phone. Swipe a task row right to complete it, left to move it to tomorrow.
- Daily plan ritual. In the morning Today asks you to pick up to three tasks; they sit at the top with a progress ring. From five in the evening (or once all three are done) it shows a recap and offers to roll what is left to tomorrow. Turn it off in Settings.
- Holidays. Settings sets your country and a country per client. Public holidays appear on the calendar (amber marker, a list under the month, the name in the day panel), as a tag on Upcoming days and in the Today hero. Festival dates that move each year are built in for 2026 to 2028 for India and Singapore; add anything else by hand in Settings, Holidays.
- Completions heatmap on Progress, 18 weeks, GitHub style.
- Weekly cloud copies. On top of the daily copy for 14 days, one copy a week is kept for 8 weeks. Both show under Earlier copies.
- Focus ambience. Rain (made on the device, no file to load) or a slow drifting gradient, from a row of chips in the Focus screen.
- A leaf burst, in the brand greens, for #TaskZero and the weekly goal. The daily goal keeps confetti.
- Empty state illustrations for Habits, an empty calendar day and an empty day in Upcoming, in the same style as Today and Notes.
- A typography pass on Notes in Preview: a reading width of about 68 characters, a larger body size and clearer heading sizes and spacing in the display face.
- A web app manifest (manifest.json, deploy it beside index.html), so Android offers a proper install. There is no service worker and no push, see below.

**Not done, on purpose**

- Push reminders when the app is closed, and a service worker. Push needs a server to send from; a service worker that caches the page can serve an old copy after a deploy, so it needs testing on the live site first.
- Attachments in Supabase Storage, Supabase Auth login, a read only client share link. Each needs changes inside the Supabase project (a bucket, policies, auth) that cannot be made or tested from this file alone.
- A timeline or Gantt view per client. Nothing blocks it; it was left out to keep this version to things that could be tested end to end.
- An activity log per task already exists: open any task and expand Activity at the bottom.

## Before v7

### v6

Everything can be arranged by dragging. The tabs (Today, Upcoming, Calendar, Board, Notes, Habits, Progress) reorder by dragging them in the sidebar, by pressing and holding them in the phone tab bar, or from Settings and More, Arrange tabs. The first five sit in the phone tab bar and the rest under More. Clients reorder from the sidebar, the Today groups, Settings, and now the client chips on the Board. In Upcoming's week view tasks drag between days and reorder within a day. Habits and notes drag into any order.

The board now opens on Board. Settings, Open the board on, changes that, including a Last tab used option.

Notes is a new tab for written notes. Type a title and press return, then keep writing. Notes save as you type, take lists, checkboxes and headings (see Preview), can be tagged to a client, pinned to the top, turned into a task, and show up in search. They sync between devices note by note, the same way tasks do.

A new mark (a checkmark that grows a leaf, in the brand greens) replaces the old favicon and the sidebar logo, with a short opening animation while the board loads. Tab changes, completions, new items, the hero scene, buttons and cards all got gentle motion. Colours, fonts and spacing are unchanged, and everything goes still for anyone with reduced motion turned on.

Your data. No existing storage key changed, so every board loads as it is. Notes live under a new key of their own. On first run this version keeps one untouched local copy of the board and, on its first sync, one untouched copy of the cloud board (it shows under Settings, Earlier copies, as Before v6). Restoring a backup file made before notes existed leaves your notes in place.

## Before v6

Latest tweaks. Your Google client ID is built in, so the Calendar tab opens straight to Connect. Tap it once, allow access, and your meetings load. If sign in ever fails, the only thing left to do is add your live site address to the Authorised JavaScript origins in your Google Cloud project. Done tasks can be cleared in one tap now, there is a Clear all button on the Done column and the Done list group, with an undo on the toast in case you change your mind. Empty tabs now sit centred in the middle of the screen instead of hugging the top. The Focus tab and stage got a visual pass, a softer setup card, a warm gradient backdrop, a progress bar under the timer, and a time readout that uses a dot rather than a colon.

Before that, three larger additions.

Primary tabs. A bar with Tasks, Calendar, and Focus. On a phone it sits at the bottom as a thumb friendly nav that respects the iPhone home bar. Your last open tab is remembered.

Google Calendar. A Calendar tab that shows your real meetings and lets you add, edit, and delete events straight from here. Because this board is a single file with no server, it talks to Google from the browser, which needs a free client ID tied to your own Google account. That ID is now baked in. It is a public identifier, not a password. The Google libraries load only when you tap Connect, so the rest of the app stays fast and works offline as before. Google only allows this over an https address, so use it on the live pratimnarayan.com or the Netlify address, not a file opened straight off the phone.

Focus. A Pomodoro tab. Pick one task, set your minutes, and start. The screen goes full and dark, showing only that task, its checklist, and a large timer. It runs focus and break rounds on a loop and keeps going until you stop it. Pause, skip a phase, tick off steps, or mark the task done from inside. A gentle sound and a banner mark each phase change if you leave that on. If you reload or your phone sleeps, the running session comes back where it should be.

Easier dates. Due date, deadline, and reminder now have one tap chips like Today, Tomorrow, Saturday, and In a week, with the native picker still there for anything precise. The reminder is split into a date and a time, and the time has its own chips like 9 am, Noon, and 6 pm. A Clear button sits beside each one.

Cleanup. The location note field is gone from tasks. The favicon you supplied is built into the page and also serves as the iPhone home screen icon if you add the site to your home screen.

## Earlier fix, still in place

The close bug was one line of CSS. The dialog backdrop set display flex, which quietly overrode the hidden attribute, so both dialogs rendered open on load and no close button could ever win. A single global rule near the top of the stylesheet now makes the hidden attribute always win. It carries a comment saying never remove it. Close buttons register on pointerdown so a keyboard opening cannot move a button out from under your finger, and there are always four ways out, the X, Cancel, tapping the dark area, and Esc on a desktop. The board still opens quietly, with reminders that lapsed while it was closed marked as seen instead of firing on open.

## What a task can hold

Title, client, assignee, priority, status, due date, hard deadline, repeat rule, reminder, labels, steps (checklist), attachments (links or small files), and free notes. Every field is editable on any task, new or old. Open a task by tapping its card or row.

## Recurring tasks

Set a Repeat rule and the board handles the rest. When you finish a repeating task it stays in your history as done, and the next occurrence is created automatically with the date advanced.

Rules available are every day, every weekday, every week on the same weekday, every two weeks, every month on the same date, every month on the same weekday position (this is your "first Monday of the month" case), and every year. Month end dates clamp sensibly, so the last day of a short month does not skip.

## Reminders

Set a reminder date and time. While the board is open in a tab it checks every thirty seconds and alerts you with a banner, plus a browser notification if you allow it. A static file cannot alert a closed phone on its own. For that your dev adds a service worker and a push service later. The reminder data is already stored on each task, so nothing needs re working when that day comes.

## Location note

This is a text note shown on the card, useful for "HDFC branch" or "site visit". True geofenced alerts that fire when you arrive somewhere need a native app, which a browser page cannot do, so this is a label rather than a trigger. Honest about that up front.

## Views, filters, board tools

Board view has three columns with drag and drop between and within them. List view groups by status, sorted by due date then priority, with Done collapsed by default. Filter by client, assignee, priority, label, or free text search. The Edit board button lets you rename or recolour clients and add or remove people.

## Data and storage

Everything lives in the browser under these keys.

```
pn_tb2_tasks           the task array
pn_tb2_comp            completions of repeating tasks
pn_tb2_exc             skipped or moved repeats
pn_tb2_cfg             clients, people and settings
pn_tb2_x               goals, streak settings, tab order, tombstones
pn_tb2_ui              view, filters, last tab and the tab to open on (this device only)
pn_tb2_notes           written notes (new in v6)
pn_tb2_time            the time log, one record per stretch in progress (new in v7)
pn_tb2_life            weigh-ins, workouts and journal entries (new in v8, no screens since v11)
pn_tb2_projects        projects and their waiting tasks (new in v11)
pn_tb2_goals           year, quarter and monthly goals and weekly tasks (new in v16)
pn_tb2_scheme          the colour scheme, Ledger or Harbour (this device only, new in v16)
pn_tb2_preupgrade_v6   one untouched local copy taken before v6 first ran
pn_tb2_preupgrade_v7   one untouched local copy taken before v7 first ran
pn_tb2_preupgrade_v8   one untouched local copy taken before v8 first ran
pn_tb2_preupgrade_v10  one untouched local copy taken before v10 first ran
pn_tb2_preupgrade_v11  one untouched local copy taken before v11 first ran
pn_tb2_preupgrade_v12  one untouched local copy taken before v12 first ran
pn_tb2_preupgrade_v13  one untouched local copy taken before v13 first ran
pn_tb2_preupgrade_v14  one untouched local copy taken before v14 first ran
pn_tb2_preupgrade_v15  one untouched local copy taken before v15 first ran
pn_tb2_preupgrade_v16  one untouched local copy taken before v16 first ran
```

Data never leaves the device. Backup downloads a JSON file, Restore reads one back, CSV downloads an Excel friendly copy. Small file attachments are stored inside the board as base64, capped at 400 KB each, with a warning when storage is tight. Use links for anything larger.

## For the dev

All logic sits in one script block at the bottom of index.html. Config constants (clients, people, statuses, priorities, repeat rules) are at the top of that block. Adding a client or person is one entry, the UI picks it up.

Every read and write goes through the small `store` wrapper, never localStorage directly. That wrapper is the single seam for adding sync. Swapping its two functions for Supabase calls turns this into a synced app across devices without touching the rest of the code. Pratim already runs a Supabase project for his finance tracker, so the same setup applies. File attachments should move to Supabase Storage at that point rather than base64 in a row.

Brand tokens are CSS variables in the `:root` block, and since v13 they hold the eleven colours of the red pen guidelines. The older token names are kept so the rest of the sheet still works: `--brand` now means ink, and `--accent` is the red. Newsreader for display, Google Sans Flex for everything else, Caveat for pen notes. The v10 layer holds the spring curves and the phone layout, and the v13 layer at the very end of the stylesheet holds everything the brand changed. To check a new colour, compare it with the list at the top of the `:root` block. Nothing outside that list should be added.
