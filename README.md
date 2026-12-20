# Pookie's Dental Hygiene Program

A password-protected timetable and school-year tracker for the dental hygiene program. It currently covers **Level 1 of 4**
(Oct 5, 2026 – Mar 27, 2027). It's built from the official L1 timetable PDF, with the
"Oct-26", "Dental Hygiene" and "Level 1" header rows and the Level 3 schedule removed.

## Features

- **Week view (Sunday to Saturday).** Colour-coded by course. Days without classes are shaded,
  and a red line marks the current time. On phones it switches to a list of days.
- **Online vs. in person.** In-person classes are solid tinted blocks with a 📍 icon, and online
  classes are dashed outlines with a 🖥 icon. Each day is labelled *On campus*, *Online* or *Campus + online*.
- **Groups.** Sessions for your groups (Pre-clinic **A**, Rad lab **A2** by default) carry a dark
  group chip. Toggle **My groups / All groups** to hide other groups' sessions or show them faded.
  You can change your groups in Settings.
- **Exams & tests** are outlined and badged. A countdown list appears on the Tasks page.
- **Sidebar legend and course filter.** It appears on the Week and Month views and is laid out as a table like the Notion page:
  a key table, then a *Current courses* table with columns Show, Code, Name and Instructor.
  Untick a course to hide its classes and deadlines from the timetable and from printouts. *Hide all*
  and *Show all* switch every course at once. The choice is synced to every device.
- **Test and exam days stand out.** In the Month view, days with a test get a light-yellow box and a ★, and days with an exam a pink
  one (on phones the date circle is ringed in yellow or pink). The Week view's day headers are tinted the same way. Timetable tests and
  exams count, and so do your own entries marked Exam / test (pink if the title says exam, final or midterm, yellow otherwise).
- **Month, Agenda and Courses views.** The Agenda is searchable and can be filtered by course.
  Each Courses card shows instructors, sessions done, the next class, the next exam, attendance and the
  weighted grade so far.
- **Edit timetable classes.** Open any class and choose **✎ Edit class**: it opens the same editor as a new calendar entry, so you
  can change the course (class), type, icon, colour, title, date and times, in person / online, room or link, notes, checklist and
  attachments, make it a task (with status, grade and weight in Deadlines) or an exam/test, turn its class checks off, or mark it
  cancelled (it stays on the calendar, faded and struck through).
  Changes can apply to just that class or to it and every later class in the same weekly slot. You can also drag a class to
  another time or day, or drag its bottom edge, in the week grid. Edits sit on top of the official timetable, sync to your other
  devices, and **Reset to timetable** undoes them; notes, ticks and carpool stay with the class.
- **Tracking.** Click any class to tick *Prepared*, *Attended* and *Notes reviewed*, and to write
  class notes for that session. The notes then appear inside that class's time block on the timetable
  (and on printouts).
- **Deadlines (Tasks tab).** Every due date is listed in date order, with columns for Class, Name, Due date,
  Status (Not started / In progress / Done / **Late** / **Missed**), Grade and Weight, like the Notion tracker. Timetable exams
  are included, and a line marks today. You can add more from the row at the bottom. The deadlines from the Notion
  "CADH L1 – Deadline Tracker" are preloaded once. So are the Brightspace due dates for the October 2026 intake (DH 102, 103, 107, 108, 110 and Level 1 Orientation),
  with their due times, point values in the notes, and course weights where Brightspace gives them.
  The DH 101 Preclinical Practice I course schedule is in too: competency tests, comprehensive instrument testing, re-testing, partner-care
  clinics #1–6 and the two Canvas drop-box deadlines are deadlines (at your Group A session times), and the rest of each week's plan is
  added to the class notes on that day's DH 101 sessions. Outline weeks are matched to the academic calendar (week 2 = Oct 13, winter
  break Dec 21 – Jan 3 skipped, week 12 = Jan 5).
- **Notes.** Free-form notes you can tag with a course, pin and search. Class-session notes are
  also listed here.
- **Assignments, due dates, events, exams and reminders.** Each one can have a checklist,
  a priority and file attachments. **Settings → Calendar export & sync** (also in the ☰ menu) builds a `.ics`
  file from exactly what you pick: dates (whole term, from today, this/next week or month, any month, or custom dates), what to
  include (classes, exams & tests, deadlines, your own events, other groups' sessions, cancelled classes), which courses and which
  entry types. Times are in Toronto time. The same panel turns on a **live calendar link**: a private URL that Google Calendar,
  Apple Calendar or Outlook can subscribe to, so new and changed events appear there by themselves (needs cloud sync; Google
  re-checks every few hours, Apple as often as every 5 minutes). The link can be given its own choices, replaced with a new one
  or turned off. Use **Import** to load a `.ics` calendar (Brightspace/D2L,
  Google, Outlook), a `.csv` file or a backup. Import marks anything already in your calendar (same day and a matching title, ignoring
  prefixes like "Assignment:", numbering and "- 10%"; or a test on a day the timetable already has one for that course) and anything
  listed twice in the file, and leaves those unticked so they aren't added twice. **Settings → Export calendar** downloads an `.ics`
  file of your schedule.
- **LEVEL UP!** (4 levels). The button stays locked 🔒 until every course in the current level is complete. A course counts as
  complete once its last class is over, or when you mark it complete on the Courses page or in the lock dialog. Once unlocked, it opens
  a wizard for the next level: term dates and days off, then courses (code, name, instructor, colour), then each course's weekly class
  periods (days, times, lecture/lab/clinic, in person or online, room, every week or every 2 weeks, optional date range), then a review.
  The 1–4 boxes in the header switch between levels you've set up. Level 1 can also get extra courses and periods
  (Courses → *Add courses & class periods*) on top of the official timetable.
- **Roomy event adder.** The quick-add card that opens after dragging on the week grid is wide enough to set the title, type,
  date, start and end time, course, in person / online and Task without opening anything else. *More options* (and *New calendar
  entry*) opens the full editor in two columns on wide screens: type, title, timing and behaviour on the left; course, colour,
  notes, checklist, attachments and grading on the right.
- **Calendar entries you design yourself.** Drag on an empty part of the week grid to create one (a quick-add card opens), or use
  *New calendar entry*. Every entry has a type, an icon, a title, a course, a colour, a date, optional start/end times or all-day, a repeat
  rule (daily, weekdays, weekly on chosen days, monthly, every N, until a date), a location, notes, a checklist and attachments.
  Three switches decide how it behaves, whatever its type: **Task** (a tick-off box wherever it appears, plus status, priority, grade and
  weight in Deadlines), **Exam / test** (EXAM badge) and **Class checks** (Prepared / Attended / Reviewed boxes like a class). Drag your
  own entries to move them and drag their bottom edge to resize. Drag a due date (or any all-day item) in the week view's *Due* row onto another day to
  reschedule it; its time, notes and everything else stay the same. Editing or deleting one occurrence of a repeating entry asks
  *This event / This and following / All events*. Repeating entries export to `.ics` with their repeat rules.
- **Entry types are yours.** There are no fixed categories: *Settings → Entry types* (or ✎ *Manage types* in the editor) lets you add,
  rename, recolour, re-icon or remove types, and choose what new entries of each type start with (task, exam, class checks, time range).
  A starter list (Assignment, Exam, Event, Reminder, Class, Meeting, Study, Prep, Commute, Work, Exercise, Appointment, Social, Other)
  can be restored at any time. Removing a type never changes the entries that used it.
- **Quick complete.** Every task has a tick box wherever it shows (week grid, month, agenda, phone lists and the Deadlines table), so
  you can mark it done without opening it. Repeating tasks are ticked off one occurrence at a time.
- **Agenda days fold away.** Tap a day's header to collapse it to just its date (with an item count) or open it again, with a smooth
  animation. *Collapse all* / *Expand all* do every day at once. Each day has a **Day done** box; ticking it marks the day finished
  (synced across devices) and folds it away.
- **Deadlines on phones** are a card list grouped into *Overdue*, *Today*, *Tomorrow*, *Later this week*, *Next week* and then by month,
  with a large tick circle on each card (the card slides away when ticked) and a status pill you tap to cycle *To do → Doing → Done*.
  *To do / All / Done* sits under the title, the totals fit on one line, search hides behind 🔍, and course, type and timetable-exam
  filters open in a bottom sheet (active ones show as removable chips). In *All*, finished items stay in their date group, struck through (past ones under *Earlier*). Tap a card for
  grade, weight, notes and the rest.
- **Notes on phones** open as a list of cards (pinned first, with a two-line preview, course and when it was last edited), a
  swipeable row of course chips, and search behind 🔍. Tapping a note opens a full-screen editor with a *‹ Notes* back button,
  📌 pin, delete and a course picker; the floating button hides while you write.
- **Week grid on phones.** The Week tab has a *List / Grid* switch. The grid scrolls sideways; tap an empty slot to add an event, or
  press and hold (about half a second) and drag to set its length, or to move your own events and classes. In the list, each day has
  a **+** button.
- **Late and Missed.** *Late* means handed in after the deadline: it counts as finished (and toward "% done"). *Missed* means not
  handed in: it leaves *To do* and *Overdue* without counting as done, and shows struck through in red. On phones, tapping a task's
  status pill opens a picker with all five statuses.
- **Finished tasks fold away by week.** In *All* (phone and desktop) each week's finished tasks collapse into one "✓ N done" row you can
  open or close; in *Done* the weeks start open. Your choice is remembered on that device.
- **Made for phones.** Below 760 px wide the views move to a bottom tab bar, the header shrinks to the logo and a ☰ menu, and
  the menu slides in from the side with LEVEL UP!, the level switcher, Import, Print, Settings, Entry types and Sign out.
  Dialogs open as bottom sheets with the Save button always in reach (drag the handle down to dismiss), and the Month view becomes
  a tap-friendly calendar with coloured dots that lists the chosen day underneath.
- **Attendance** on every class in the week grid and the phone list: click the box once for ✓ *Attended*; click a marked box to
  change it to ◷ *Late* or ✕ *Missed* (or clear it). The class popup has the same three buttons. The Courses page shows
  "attended (%) · late · missed" per course; late counts as attended.
- **✊ Fuck Doug Ford mode** (Settings). Swaps in the timetables issued for Oct 26 – Dec 18, 2026 (online lectures, no pre-clinic, in-person rad lab rotations
  from Nov 23, and the DH 106 (Nov 18) and DH 110 (Dec 18) final exams in Classroom A & Lab) in place of the official timetable for those weeks, across every view, the deadline list,
  the Courses page and printouts. A red "✊ FDF mode" chip shows in the header while it's on. Turning it off brings the official
  timetable back; notes and ticks on both versions are kept. Your own entries and deadlines aren't changed.
- **Drag to delete.** While you drag an event, a class or a due date in the week grid, a 🗑 bin appears at the left of the calendar;
  drop it there to delete your own entry (repeating ones ask which) or take a class off the schedule. An **Undo** button follows.
- **Quick cancel / remove.** The 🗑 at the top right of a class popup (or the class editor) cancels the class (kept, faded and crossed
  out) or removes it from the schedule, with an **Undo** button. Removed classes can be restored in Settings. For your own entries
  the 🗑 deletes the entry.
- **Notes formatting.** In any notes box, **Tab** indents and **Shift+Tab** outdents; start a line with `- ` (or `• `, `* `, `1. `) and
  Enter continues the list, Enter on an empty item ends it. A small *List / Indent / Outdent* bar does the same on phones.
- **Seasonal themes** (same Settings switch as the holiday themes), each with its own colours in light and dark mode, logo, buttons
  and click bursts:
  - **Winter** (Dec 20 – Mar 19): icy blue, light snow falling, a bobble hat on the tooth; 🎄 on Dec 24–25, 🎆 on Dec 31 and Jan 1, 💝 on Feb 14.
  - **Spring** (Mar 20 – Jun 20): fresh green and blossom pink, cherry-blossom petals drifting down.
  - **Summer** (Jun 21 – Sep 21): sea teal and sunshine, a slowly turning sun behind the corner of the page; 🍁 on Canada Day.
  - **Fall** (Sep 22 – Dec 19, apart from Halloween): rust, amber and cranberry on warm parchment, a few leaves drifting down.
  - **Birthday** (Jan 5 – 9, takes over from winter): party pink and purple, a party hat, balloons floating up, a "Happy birthday,
    Pookie!" banner and a burst of confetti the first time the site opens each day.
- **Event themes** take over from the season for their days only, then the season comes back. Each has its own colours (light and
  dark), logo, title emoji, click bursts and decorations:
  - 🎆 *New Year* (Dec 31 – Jan 1, confetti once a day) · 🧧 *Lunar New Year* (eve to day 3, swaying lanterns; dates built in to 2032)
  - 💘 *Valentine's* (Feb 10 – 14) · ☘️ *St. Patrick's* (Mar 15 – 17) · 🐣 *Easter* (Good Friday – Easter Monday, worked out each year)
  - 🦷 *Dental Hygiene Week* (assumed to be the first full Sunday–Saturday week of April) · 🍁 *Canada Day* (Jun 30 – Jul 1)
  - 🦃 *Thanksgiving* (the Saturday – the 2nd Monday of October) · 🌺 *Remembrance Day* (Nov 11, calm: no bursts, a quiet banner)
  - 📚 *Exam focus*: on any day you have an exam in the timetable, and the 5 – 2 days before the term ends, the site goes calm
    and plain (no decorations or bursts) with a "You've got this" banner. This beats every other theme.
  - 🎓 *Term done* (the last 2 days of term): a celebration banner and confetti.
  - Order when two overlap: exam focus → birthday → term done → the holidays above → Halloween → the season.
  - Add `?skin=<name>` to the address to preview any of them (`newyear`, `lunar`, `valentine`, `stpat`, `easter`, `ndhw`, `canada`,
    `thanks`, `remembrance`, `focus`, `endterm`, `winter`, `spring`, `summer`, `fall`, `birthday`, `halloween`); `?skin=` goes back to normal.
- **Holiday themes.** The site dresses up by itself for a few days a year, using your device's date. 🎃 *Halloween* (Oct 25 – Nov 1):
  pumpkin-orange and purple colours (a dark version in dark mode), a witch hat on the logo, bats, a cobweb and spider, a jack-o'-lantern
  "New calendar entry" button, 🎃👻🦇🍬 click bursts and a pumpkin on Oct 31. Turn it off in Settings; add `?skin=halloween` to the
  address to see it on any day. Printouts never change.
- **Hearts & stars** ♥★ burst out of some clicks (can be turned off in Settings, and stay off if you've asked your device to reduce motion).
- **Print** (landscape, made to work in black and white: in person = solid box with a thick bar, online = dashed box,
  exam/test = thick double border + the word EXAM/TEST).   - *Weekly planner* (1 page per week): a large timetable where every class has ☐ Prep ☐ Att ☐ Rev boxes and every event or due
    item has a ☐ box (printed ☑ if already ticked on the site), plus your class notes where they fit. Below it is an empty, lined
    notes box for each class and a *Reminders & to-do* box.
  - *Course notes sheet* (1 page per week): the whole page is lined note blocks, one per class that week (with its class
    times), plus a *Reminders & to-do* block that stretches over any spare space.
  - *Full-page timetable* (1 page per week): the planner's timetable stretched over the whole page, with the same tick boxes,
    notes and carpool status, and no note blocks.
- **Password protection** for every page, file and API call. Sessions last 30 days.

**Home-screen app.** On iPhone, open the site in Safari and choose Share → *Add to Home Screen*. On Android, open it in Chrome and choose
⋮ → *Add to Home screen* / *Install app*. It installs as "Pookie's DH" with the sparkly tooth icon and opens full screen.
iPhone keeps home-screen apps' logins separate from Safari, so you'll be asked for the password once inside the app.
The icons are generated from `public/favicon.svg` with `node tools/make_icons.mjs`.

Keyboard shortcuts: `←`/`→` change week or month, `T` jumps to today, `N` adds a new item,
`P` prints, and `1`–`6` switch views.

## Deploy to Vercel

1. Import this repository in Vercel (**Add New → Project**). No build settings are needed,
   because `vercel.json` already sets them.
2. Under **Settings → Environment Variables**, add `APP_PASSWORD`, set to the password you want.
   You can also add `AUTH_SECRET` (any long random string) for extra cookie-signing entropy.
3. Deploy. If no password is set, the site refuses every request.

### Sync between devices and backups (Turso)

Without storage, notes and deadlines are saved in the browser you used. With a Turso database, everything
(notes, deadlines, class check-ins, grades, settings and attachments) is saved online. Any device you sign in on
gets the same data.

1. In the Vercel project, open **Storage** and create or connect a **Turso** database to the project.
   This adds `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN`. Names with a custom prefix
   (e.g. `STORAGE_TURSO_DATABASE_URL`) also work.
2. Redeploy, because new environment variables only apply to new deployments. The header will then show **Synced**,
   and **Settings** will say "Cloud sync is on (Turso database)".

The app creates its one table (`kv`) by itself. Every save also writes that day's **backup**, and
the last 30 days are kept. In **Settings → Cloud backups** you can download any of them as a file or restore it.
Restoring makes that day's version the current one on every device.

Anything saved in a browser before the database was connected is uploaded the first time that
browser opens the site.

Upstash Redis (`KV_REST_API_URL` / `KV_REST_API_TOKEN`) is still supported as an alternative.
Attachments of up to 2.5 MB are stored in the cloud. Without cloud storage, attachments of up to 1 MB
are stored on the device only.

## Run locally

```bash
cp .env.example .env.local   # set APP_PASSWORD
npm run dev                  # http://localhost:3000
npm test
```

To try out cloud sync locally without a database, set `LOCAL_STORE_FILE=.data/store.json`.

## Project layout

```
middleware.js        Vercel Routing Middleware – password gate for everything
api/login.js         POST password → signed HttpOnly cookie
api/logout.js        clears the cookie
api/data.js          GET/PUT synced user data (notes, tasks, checks, settings)
api/files.js         attachment upload/download
api/ical.js          live calendar feed (secret-link GET for calendar apps; signed-in PUT from the site)
lib/auth.js          HMAC-signed session tokens (Web Crypto, Edge + Node)
lib/store.js         Turso (libSQL HTTP) / Upstash storage + daily backups (+ local JSON file for dev)
public/              the app (index.html, app.js, styles.css, schedule.json, login.html)
tools/               scripts that rebuilt schedule.json from the timetable PDF
dev-server.js        local stand-in for Vercel
```

## Updating the timetable

`public/schedule.json` was generated from the PDF by reading the cell geometry
(`tools/extract_timetable.py`, which needs `pdfplumber` and `pypdfium2`) and then cleaned up by
`tools/normalize_timetable.py`. If a revised timetable is released:

```bash
python3 tools/extract_timetable.py L1_Timetable.pdf raw.json
python3 tools/normalize_timetable.py raw.json schedule.json
```

Then copy the result to `public/schedule.json`, check a few weeks against the PDF, and run `npm test`.
Session IDs are derived from the date, time, course and title, so notes and checks on sessions
that haven't changed are kept.
