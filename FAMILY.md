# The Vitruvius family: house rules

Vitruvius is Doug's personal "operating system": a family of small apps that share one login, one
database and one look. The app names come from Vitruvius's three principles of good design:

| Principle | App | What it does | Lives at | Code |
|---|---|---|---|---|
| *Firmitas* (strength) | **Firma** | Workouts and body weight | [douglewis4.github.io/health-tracker](https://douglewis4.github.io/health-tracker/) | `DougLewis4/health-tracker` |
| *Utilitas* (usefulness) | **Utilis** | Daily tasks and weekly goals | [douglewis4.github.io/utilis](https://douglewis4.github.io/utilis/) | `DougLewis4/utilis` |
| *Venustas* (beauty, delight) | **Venusta** | Not yet built | — | — |

This repo (`DougLewis4/shared`, served at `douglewis4.github.io/shared/`) holds what every app shares.

| File | What it is |
|---|---|
| `theme.css` | The family look: colours, fonts, corner sizes. **Every app loads this file**, so one edit restyles them all. |
| `firestore.rules` | Backup copy of the database security rules. The live copy is in the Firebase console. |
| `FAMILY.md` | These house rules. |

---

## The rules

1. **One login, one database.** Every app uses Firebase project `fitness-tracker-11a95`, with the
   same invite list and the same sign-in flow (verified email, on the invite list, or the admin).
2. **Each app keeps its data in its own folders** under `users/{uid}/…`. Folder names must be
   unique across the family: check the data map below before choosing one.
3. **An app writes only its own folders, but may read anyone's.** That way, one app can't damage
   another's data, while the apps can still feed each other.
4. **Anything one app adds to another app's world is labelled.** For example, each Utilis task has a
   `source` field saying which app created it.
5. **Style with the theme's names, never raw colour codes.** Use `var(--accent)`, not `#E08A45`.
6. **Every app lives on the same web address** (`douglewis4.github.io/<app>/`), so one sign-in in a
   browser covers them all.
7. **Offline copies stay in their own lane.** Each app's service worker names its caches with its own
   prefix and only ever deletes its own (Firma: `vitruvius-app-…`, Utilis: `utilis-app-…`).
   Browser storage keys follow the same rule (Utilis: `utilis_…`).

---

## Data map

Everything lives under `users/{uid}/` in the shared database.

| Folder | Owner | What's in it |
|---|---|---|
| *(the profile record itself)* | Firma | Custom exercises and other profile details |
| `workouts` | Firma | One record per workout. **Utilis reads `date` (YYYY-MM-DD) and `cardio` (minutes) to count linked goals: keep those two fields as they are** |
| `bodyweight` | Firma | One record per weigh-in |
| `whoop` | Firma | One record per day, named by date (`2026-12-17`): `recovery` (%), `hrv` (ms), `restingHr`, `sleepHours`, `sleepPerformance` (%), `strain`, `calories`. Copied from WHOOP so other apps and devices can read it |
| `whoopWorkouts` | Firma | One record per activity WHOOP recorded: `date`, `sport`, `minutes`, `strain`, `avgHr`, `maxHr`, `calories`, `distanceKm`. Kept apart from `workouts` so nothing is counted twice |
| `tasks` | Utilis | One record per task or weekly goal (fields in Utilis's README) |
| `routines` | Utilis | One record per repeating task: the pattern each week's copies are made from |

Add a row here **before** a new app starts saving data.

**Shared quote of the day:** Firma and Utilis both read the quote list from `shared/quotes.js`, so
they always show the same quote on the same day. Edit the list there, never inside an app. The
statue of the day comes from the same file (`statueNumber`), so both apps show the same statue too.
Each app keeps its own copies of the five `statue-*.webp` pictures, listed in the same order.
After changing `quotes.js`, raise the `?v=` number where each app imports it, so phones holding an
offline copy fetch the new one.

---

## Starting a new app (checklist)

- [ ] Pick a folder name that isn't in the data map, and add it to the map
- [ ] Copy the Firebase setup and sign-in flow from Utilis (`app.js`, the "Firebase" and "Accounts" sections)
- [ ] Load the shared theme first, before the app's own styles:
      `<link rel="stylesheet" href="../shared/theme.css">`
- [ ] Load the same Google Fonts link as the other apps
- [ ] Give its service worker and browser-storage keys their own prefix (rule 7), and let it cache
      `/shared/` files so the theme works offline
- [ ] Make an icon in the family style: Midjourney, using the same ring as Firma and Utilis. Put the
      source picture in `tools/` and copy Utilis's `tools/make_icons.py`
- [ ] New public GitHub repo, then turn on GitHub Pages (branch `main`, folder `/`)
- [ ] No security rule change is needed: the rule already covers every folder under `users/{uid}/`
- [ ] Add a link to it from the other apps' menus

---

## Changing the look

Edit `theme.css` here and publish it. Both apps pick up the change within a load or two. Check both
apps afterwards, because a mistake here shows up everywhere.

## Design patterns

Ideas that `theme.css` can't hold. Utilis's Tasks screen is the working example of all of them.

- **Statue banner + pull-up card (phone):** the statue and the quote of the day stay still at the top,
  and the content sits on a card you pull up over them. The card snaps back to the top only when you
  are heading up, and it never pulls down past the statue's bottom edge.
- **Glass card:** the card's top is see-through and blurred, so the statue shows through softly, and it
  turns solid further down where the lists are, so text stays easy to read.
- **Desktop banner:** the statue takes only the right-hand third, runs to the top and right edges of
  the window, and fades into the page. The quote sits on the plain page to its left.
- **Redraw the content, never the banner:** a tap redraws only the card. The statue fades in once,
  when the app opens.
- **Motion is quick and gentle:** about 0.3 s for slides (the week change), 1 s for the ring filling up.
  Everything that moves stops when the phone is set to reduce motion.
- **iPhone rule: text boxes use 16px text on phones.** Anything smaller and iPhone zooms the page in
  while you type.
- **iPhone rule: no blur filter (`backdrop-filter`) on the fixed header bar.** iPhone Safari can leave
  it stuck and smear the logo. Use a nearly solid dark background instead.

## Changing the security rules

Edit the rules in the Firebase console (Firestore Database → Rules → Publish), then paste the same
text into `firestore.rules` here, so the backup stays current.
