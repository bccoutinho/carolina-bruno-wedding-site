# Carolina & Bruno — wedding website & RSVP

> **Optional backend publish (1 Nov 2026):** `apps-script/Code.gs` now also sends each live
> invitation's kid seats and single/family type with the control page's data. The control
> page works without it (it looks those up per open invitation through the guest-link
> lookup, which takes ~15 s extra); once published it gets them in one go and skips the
> lookups. To publish: steps 2 and 6 of "Publishing a backend change" below.

**Pousada Castelo de Alvito** (Largo do Castelo, 7920-999 Alvito, Beja), **Saturday
19 June 2027, 12:00**; guests welcome from 18 June. This repo is the guest website
(GitHub Pages) **and** its backend code. It is **public** — never commit guest data,
passwords or keys. (The old private planning repo `Carolina_Bruno_wedding` is no
longer where the website lives.)

- **Site:** `https://bccoutinho.github.io/carolina-bruno-wedding-site/?i=<code>`.
  Pushing to `main` deploys it (Pages, ~1 min). Bump the `?v=` on `app.js` / `style.css`
  in `index.html` when they change, so browsers fetch the new files.
- **Test link:** the "Carolina Mattsson (test)" row's Link on the Invitations tab
  (add `&reset=1` to start fresh).
- **Control page:** `admin.html?admin=<ADMIN_KEY>` — headcounts, who's replied, CSV,
  open/close. The key is a Script property in Apps Script (not in this repo).

## Where the data lives: the "Master Guest List" Google Sheet
`https://docs.google.com/spreadsheets/d/1dB3GTqQdIw38SFQcdaA8KdFXWXu34uFhD_vWtBXYPRs/edit`
— in the shared **Wedding RSVPs** Drive folder; both of us edit. Agents use the Google
Drive + Google Sheets connectors, signed in as the person they work for (Google sharing
is the only access control).

- **Summary** — expected guests ± range (unreplied seats count at their Likelihood
  rate; rates editable), room left vs venue capacity (an input), what inviting every
  "Maybe later" would add, beds needed / assigned / free.
- **Invitations** — one row = one invitation = one link = one reply. `Code` (random,
  never change once sent), `Invitation` (internal name), `Greeting` (guests see "Dear
  <Greeting>,"), `Side`, `Circle`, `Tier`, `Status` (Invite / Maybe later / Not inviting —
  **only "Invite" links work**), `Type` (single → plus-one button; family → "did we miss
  someone?"), `Sent`, `Reply by` (deadline, goes into the Link), formulas `Seats, Replied, Attending, Coming, Link`, `Notes`.
- **Guests** — one row per person. Ours: `Invitation` (dropdown), `Name` (blank = not
  known yet, highlighted), `Kid`, `Age` (kids only: age on 19 June 2027 — feeds the
  Summary's catering 6–11 and extra-bed 10+ counts; guests never see it), `Likelihood`,
  `Room` (dropdown from Rooms), `Notes`.
  Filled by replies (grey): `Coming, Arrives, Needs room, Seat, Dietary`; `Expected` is
  a formula.
- **Replies** — one row per submission, appended by the backend; latest per Code wins.
- **Rooms** — every bed in and around Alvito, with `Sleeps / Assigned / Free` formulas.
- **Tasks** — planning to-dos.

### Adding a guest
- **To an existing invitation:** add a **Guests** row — pick the `Invitation`, type the
  `Name`, tick `Kid` if needed, set `Likelihood`.
- **A new invitation:** add an **Invitations** row (`Invitation`, `Greeting`, `Side`),
  then their people on **Guests**. Leave `Code`, `Status`, `Type` blank: the backend's
  on-edit trigger fills Code (10 random chars from `abcdefghijklmnopqrstuvwxyz234567`),
  Status = **Maybe later**, Type = family, and a `Seat` for each Guests row. An agent
  can write a fresh unique code itself the same way.
- **Switching Status to Invite is a deliberate decision** — that's what makes the link
  work. Don't edit the grey columns or a Code that has been sent.

## How a reply flows
Guest opens `?i=<code>` → `GET` (JSONP) returns the invitation (greeting, people with
Seat IDs) + their latest reply → they answer → `POST` → the backend appends to
**Replies**, updates **Guests** by Seat (Coming / Arrives / Needs room / Dietary; a
corrected name replaces the old one, old name goes into Notes; names typed into blank
seats fill them; people left out or unticked → "no"; plus-ones → new rows "Added by
reply"), saves hometown photos to the **Wedding Hometown Photos** folder, emails a
summary to Bruno, and writes `<code>.json` to Wedding RSVPs (the control page reads those).

## Files
- `index.html`, `assets/app.js`, `assets/style.css` — the guest site (one page wizard;
  first visit = linear, return visit = edit menu).
- `admin.html` — control page.
- `apps-script/Code.gs` — the backend (Google Apps Script web app, run by Bruno's
  account). `/exec` URL is `EXEC` in `assets/app.js` and `admin.html`.

## Publishing a backend change (Apps Script)
The backend does **not** update itself from GitHub — the website does (push = live), the
backend only runs what's pasted into the Apps Script editor and published as a new
version. It runs as **Bruno's** Google account, so Bruno does these steps (or someone
he has shared the script project with — but then check "Execute as" in step 5, because
publishing may switch the backend to run as them).

1. **Open the project.** script.google.com → My Projects → the wedding project (its
   `Code.gs` starts with "RSVP backend for the Carolina & Bruno wedding site").
2. **Replace the code.** Open
   `https://raw.githubusercontent.com/bccoutinho/carolina-bruno-wedding-site/main/apps-script/Code.gs`
   (allow a few minutes after a push), ⌘A ⌘C; in the editor click inside `Code.gs`,
   ⌘A ⌘V, then ⌘S. No red error should appear, and the function dropdown next to
   Run / Debug should list the functions (e.g. `installTriggers`).
3. **Password — first time only.** Gear icon (Project Settings) → Script properties →
   Add script property → `ADMIN_KEY` = the control-page password → Save script
   properties. (The code is public, so the password lives here, not in `Code.gs`.)
4. **Triggers + permissions — first time, or whenever Google asks.** Back in the Editor
   (`< >` icon), choose **`installTriggers`** in the function dropdown → **Run**. If
   Google asks for permission: Review permissions → pick the account → **Advanced → Go
   to <project> (unsafe)** → **Allow** ("unsafe" is just Google's wording for a personal
   script). The log should end with "Execution completed". This installs the on-edit
   trigger that fills Code / Status / Type / Seat for rows added to the sheet by hand.
5. **Publish.** Deploy → **Manage deployments** → the **pencil** on the existing Web app
   deployment → Version: **New version** (add a short description) → keep **Execute
   as: Me** and **Who has access: Anyone** → **Deploy**. The `/exec` URL stays the same,
   so nothing else needs updating.
6. **Check it's live.** Manage deployments shows the active version number and date.
   Then open the test link (Invitations tab, "Carolina Mattsson (test)" → Link): it
   should greet "Dear Carolina," with her three people pre-filled. A test reply should
   add a row to Replies and fill Coming / Arrives / Needs room on her Guests rows.

**Later:** `clasp` (Google's command-line tool for Apps Script) can replace steps 1–2
and 5 with `clasp push` + `clasp deploy -i <deploymentId>` run from this repo. One-time
setup on Bruno's computer: Node, the Apps Script API switched on at
script.google.com/home/usersettings, `npx @google/clasp login`, and a `.clasp.json` with
the Script ID (Project Settings → IDs) and `"rootDir": "apps-script"`. Steps 3–4 still
need the browser.

## Reply-by date per invitation
`index.html` holds the standard date (`.reply-date`, two places). A link can carry its own:
`?i=<code>&reply-by=10-February-2027` (day-Month-year, English month name). The sheet does
this by itself: fill in **Reply by** on the Invitations tab and the `Link` column includes
it; blank = the standard date. Always copy the whole Link, also into PDFs/QR codes.
(`&r=2` is an early form of the same thing, kept working for 10 February 2027.)
