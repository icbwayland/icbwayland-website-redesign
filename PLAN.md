# ICB Wayland — Build Plan (Phase 2)

Living spec. Updated as decisions are made and work ships.
Last updated: 6 September 2026, after the content-refresh pass.

---

## Confirmed facts

- **Founded 1979** (1400 AH). The old redesign said 1982 — that is wrong and must
  be corrected everywhere it appears.
- History: Sunday school began 1979 in a Cambridge public school facility. Property
  at 126 Boston Post Road bought 1986 (12-room house, 1.75 acres). Moved in 1988.
  New structure early 1990s. Adjacent parcel 1999 for parking. Renovation approved
  April 2002, construction 2004, reopened Fall 2005 (added 10,000 sq ft to the
  existing 5,200 sq ft; educational space for 400).
- **Google Calendar is live and maintained**: `icbcalendar@icbwayland.org`
  → embed it directly, no manual event entry needed for the main calendar.
- **Facilities booking form** (verified live): https://forms.gle/KWbdEzghSwjwVYZLA
- **Facilities policy PDF** is current, dated 1 December 2025.
  Full extracted text saved at `_source-content/facilities-policy-text.txt`.
- Social Hall max capacity: **160**.
- Facilities contact: `facilities@icbwayland.org`

### Youth group links (from linktr.ee/icbyg)
- Registration 2025-2026: https://docs.google.com/forms/d/1dylOTYnEggEu01FBKMjlDfmc5E9kw_q1eOaBKrM0EY8/viewform
- Honor Code: https://docs.google.com/document/d/1d79oGsFgU81cLf5etuqQhw8lS0dudHCuENHOjpQ6CfU/edit
- Instagram: https://www.instagram.com/icbwayland.yg/ (link only for now)

### School portals
- Parents: https://icbwaylandss.sunwebapp.com/
- Teachers: https://icbwaylandss.sunwebapp.com/admin/

---

## Site map (target)

- **Home**
- **About** (section landing page with cards)
  - History (was "About ICB") — include Objectives on this page
  - Membership
  - Management (Board + Committees combined)
  - Contact
- **Support Us**
- **Facilities** (section landing page)
  - Facilities Rental (rates, rules, booking form link)
  - Wedding Services
  - Funeral Services
  - Family Matters
- **Prayers**
  - Friday Prayers
- **School** — short page linking the necessary things
- **Calendar** — embedded Google Calendar; no past events, no ongoing activities
- **Youth Group** — one page, two tabs. Events tab opens by default so
  upcoming events are the first thing a visitor sees.
  - Upcoming Events (entries with date, description, signup link)
  - Welcome to YG (registration form, honor code, Linktree, Instagram)
- **Outreach** — keep, expand with more content from the original site

### Removed / dropped
`resources.html`, `newsletters.html`, `iftars.html`, `ramadan.html`,
`fooddrive.html`, `collegescholarship/`, `directions.html`, and the Programs page
(`gem.html`).

`news.html` was **kept** and rebuilt after all — the press archive is real,
credible material and the links that still resolve were worth carrying over.
`resources.html` was built and then removed at Taymour's request.

---

## Architecture decisions

| Area | Decision |
|---|---|
| Preview → production | Git branch model. Admin saves to a `preview` branch → Vercel builds a preview URL → admin reviews → "Publish Live" merges to `main`. |
| Youth flyer images | Uploaded through the portal, committed into the site repo. No external image host. |
| Portals | **One** admin app with three roles (main / school / youth). Each role sees only its own sections. |
| Content fidelity | Verbatim from the original site. Fix typos only. |
| Navigation | Section landing pages with cards. **No hover dropdowns** (better for elderly and touch users). |
| URLs | Clean and readable: every page is `folder/index.html`, served as `/prayers/`, `/about/history/`. Done with folders rather than Vercel's `cleanUrls` so the local preview server behaves identically to production. `vercel.json` 301s the old `.html` URLs. |
| Asset caching | `styles.css`, `content.js` and `app.js` carry a `?v=` stamp. **Bump it whenever one of those three changes** — a stale copy of `content.js` will crash against newer `content.json` data. |
| Publish authority | Anyone who can edit can also publish. *Revisit later if the board wants approval gates.* |
| Youth signup | Each event has a "Signup Link" field; they paste the Google Form URL. No signups collected on our site. |

---

## What each role can edit

**Main admin** — prayer times, Friday speaker/khatib, announcement banner, events,
Sunday school time, contact and social links, donate URL.

**School admin** — Sunday school hours, school calendar, admission info and links,
school contact. Eventually able to replace the curriculum PDFs.

**Youth admin** — youth events only (flyer image, title, description, date,
signup link) plus the youth page intro text.

---

## Specific changes requested

- [x] Founding year 1982 → **1979** everywhere
- [x] Remove the Programs page
- [x] Add the **khatib** for Jumu'ah — now a dated, admin-editable schedule on
      the Prayers page; the soonest upcoming date is derived automatically as
      "this week's khateeb", and past dates drop off on their own
- [ ] Preview → production publishing flow

---

## Build order

1. [x] Nav restructure + section landing pages for all sections — **done**.
   Root-relative paths site-wide (required for the new folders), rebuilt
   `app.js` active-nav logic (path-based, not filename-based, since several
   pages now share the name `index.html`), 9-item nav with no dropdowns.
2. [x] Port verbatim content: About (History/Objectives, Membership,
   Management, Contact) and Facilities (+ wedding/funeral/family matters) —
   **done**, using content already scraped and verified against the live
   site. School and Youth also fully built. Outreach **is** now expanded:
   the full 12-question Outreach FAQ was ported in, and School Admission and
   the press archive were brought over from the old site.
3. [x] Calendar page: the live Google Calendar (`icbcalendar@icbwayland.org`)
   is now embedded, replacing the hand-built event list. The weekly rhythm
   (daily prayers, Jumu'ah, Sunday School) stayed as a section beneath it,
   since those repeat rather than appearing as calendar entries.
4. [ ] Preview → production pipeline (set up early so it can be demoed)
5. [ ] Three-role admin portal
6. [~] Youth events — **wired up**. `youthEvents` is now a real field in
   `content.json`, rendered on the Youth page and editable in the admin
   (date, title, details, category, signup link). Flyer *image upload* is
   still to do; until then an event shows as a dated card without artwork.

### Notes from this pass
- Board and Committee rosters include real names, and the Funeral Services
  page includes two personal cell numbers (Aijaz Baloch, Muneeb Khan) exactly
  as published on the live site. **Still unresolved** — flagged twice, no
  decision yet.
- Membership online renewal **is** wired up. The real PayPal cart form
  (`hosted_button_id` VBNU2YYYNYDEL) was pulled from the live page's HTML and
  embedded directly, fee dropdown and all. Donations use the real buttons too
  (Z25J5QYZZSYSE general/Zakat, 6UJSCMDHAP22E humanitarian). None have been
  click-tested end to end by a human — worth doing once before launch.
- The old site's PDFs and the Adhan recording are now **self-hosted** under
  `/documents/`, so nothing breaks when icbwayland.org is switched off.

### Audit pass — 26 August 2026
Full-site review; everything below was found and fixed in one pass.
- **Dated content now expires by itself.** Events, youth events, and Friday
  khateebs are filtered against today's date in `content.js`. The homepage had
  been showing May events as "upcoming" in late August. Volunteers maintain
  this site, so it needed to stop going stale on its own rather than relying
  on someone remembering to prune.
- **`data-youth-events-container` was a dead hook** — the Youth page promised
  events would appear once leaders added them, but nothing could ever fill it.
  Now backed by real data and an admin editor.
- **The admin's offline fallback held a decommissioned donate URL** and stale
  prayer times. Synced, flagged `mock: true`, shown behind a clear warning
  banner, and publishing is now blocked outright while on stub data.
- Added `sitemap.xml`, `robots.txt`, canonical URLs, a designed `404.html`,
  and `vercel.json` cache headers. Canonicals assume the site takes over
  **icbwayland.org** — change the `BASE` value if the domain differs.
- Added `?v=` cache-busting to CSS/JS. Without it, returning visitors keep
  running the previous deploy's JavaScript. The version must be bumped by
  hand on each change; forgetting it once during this pass served a stale
  `app.js` and broke nav highlighting until the stamp was raised.
- URLs are now clean (`/prayers/` rather than `/prayers.html`). Pages moved
  into folders, links/canonicals/sitemap rewritten, and the old `.html`
  paths 301 to the new ones.
- Accessibility: hamburger state no longer goes stale when the menu closes by
  outside-click, Escape closes it, youth tabs got full tab/tabpanel wiring
  with arrow-key navigation, and the membership fee dropdown got a label.
- Footer "last updated" is now stamped automatically on publish instead of
  being a hand-typed date that sat months behind.

---

## Parked for later

- **Guided facilities booking tool.** Replace the Google Form with a friendlier
  flow that walks a non-technical or elderly renter through what they need and
  calculates the cost up front. All the pricing logic needed for this already
  exists in `_source-content/facilities-policy-text.txt`.
- Pulling the youth Instagram feed onto the site instead of just linking it.
- Per-person logins / approval gates on publishing, if the board wants them.
- Flyer image upload for youth events (the rest of the youth event flow is done).
- Confirm the production domain and Vercel project. Canonicals and the sitemap
  currently assume `icbwayland.org`.
- `ICBFacilitiesRentalPolicyAgreement.pdf` is 5.3 MB — worth compressing before
  launch, it is a heavy download on a phone.


## Content refresh — 6 September 2026

- **Section renamed Facilities → Services**, matching the original site's own
  nav. Folder moved too (`/facilities/` → `/services/`) so the label and the URL
  agree, with `/facilities/*` redirecting. "Facilities Rental" kept its name, and
  the word stays untouched inside verbatim prose.
- **Nav breakpoint fixed.** The horizontal nav needs 1050px (763px of links plus
  the 209px logo) but only collapsed at 768px, so between those widths the
  Support Us pill was squeezed until its label wrapped out of the rounded
  background. Hands over to the hamburger at 1080px now.
- **The prayer bar says what it is.** It now reads "ICB Iqamah · Next: …", and on
  phones the label stacks above the times instead of being hidden, so a bare row
  of numbers can't be mistaken for the astronomical times for Boston.
- **Boston prayer schedule restored** at `/prayers/schedule/`, linked from the
  Prayers page, with the printable PDF self-hosted. The source table's markup was
  broken (Date cells opened `<TD>` and closed `</TH>`), so it needed anchor-based
  parsing rather than row parsing.
- **Google Calendar embedded** on the Calendar page.
- **School page brought current**: the day is now two programmes (10:30–1:30 and
  2:00–5:00), not one 10:30–4:30 block, with the 2026-27 timetables. Sunday-school
  Zuhr corrected from 12:30 PM to 1:15 PM in `content.json` — the old value
  contradicted the school's own schedule.
- **Board and committees brought current** and split into three tabs (Board,
  Committees, Forms & Requests). Faiza Khan is President; the appointed Director
  of Operations and Director of Security rows are new. Official Event Booking and
  Facilities Maintenance Request now live under the Forms tab.
- Homepage: In the News section removed (footer link kept); second hero button is
  now Visit or Request a Speaker, since the prayer bar directly above it already
  linked the full schedule.
- Rental page: the booking form moved to the bottom, beside the policy download.
- Donate page: the 501(c)(3) line appeared twice; the second now carries the
  Tax ID, 04-2689954.
- Eid capitalised throughout.

### Resolved
- The Outreach committee description named **Open Mosque Day**, which is not a real
  ICB event. On Taymour's instruction the tail is now general rather than naming
  events: it ends "arrange visits that welcome the wider community into the center."
  The Outreach Iftar is no longer named either.

### Worth knowing
- The Facilities Maintenance Request form returns 401 to anonymous requests, so it
  likely needs a Google sign-in. Fine for committee members, a dead end for anyone
  else who clicks it.

## Layout and portal pass — 6 September 2026

- **Friday Prayers card reworked** (`/prayers/`). It was stretching to match the
  tall Iqamah table beside it, so on any week with no khateeb posted it read as a
  large empty panel. The grid is now `align-items: start` so the card sizes to its
  own content, and it leads with a Khutba / Iqamah stat pair, which is the question
  the card exists to answer. The no-khateeb copy now says Jumu'ah still runs at the
  times above instead of only reporting an absence.
- **SunWeb portals promoted** on the School page: parent and teacher cards sit
  directly under the hero, above the mission statement. All three SunWeb links
  moved from the retired `icbwaylandss.sunwebapp.com` to `sunweb.us`.
- **School hours contradiction fixed.** The New Families paragraph still quoted
  10:30–1:15 and 1:30–4:30 while the timetable below it said 10:30–1:30 and
  2:00–5:00. Checked against the live original, which publishes the latter; both
  now agree.
- Homepage Quick Access card reads "Visit / Request a Speaker", matching the hero.

### Admin portal: school section
There is one portal, not one per page: a single dashboard with sections that all
publish to `content.json`. Its Sunday School section held exactly one field, the
Zuhr time, which did not even render on the School page (only on `/prayers/`).

Now editable: school year label, Zuhr, Asr, and both admissions date tables.
Dates are free text rather than ISO, because the school publishes ranges
("Jul 1–Aug 15, 2026") beside single days and these are printed as written, not
sorted or date-filtered. Between school years each table says the dates have not
been announced yet rather than collapsing to a bare border.

### Portal coverage, as it stands
| Page | State |
|---|---|
| Homepage | Covered: prayer bar, announcement banner, events |
| Prayers | Covered: Iqamah times, khateebs, school Zuhr/Asr |
| School | Covered for the annual churn. Staff roster still hardcoded |
| Youth | Events only. Registration year and page copy still hardcoded |
| About / Services / Outreach | Not covered, and mostly static by nature |

### Next
- **Youth page is stale**: it still says "2025–2026 Registration". Either bind that
  to the portal or update it by hand.
- School staff roster is 20+ people across three tables, several rows holding
  multiple names. Worth a portal section only if it actually turns over; ask first.


## Three portals — 7 September 2026

Taymour asked for **three portals for frequently changing content**, not an
editor for every word on the site. An earlier pass on 6 September misread
"everything" and built a block-based content system with a build step; that was
reverted (commit a6889a7), and the shipped HTML is unchanged by the round trip.

### The split
One dashboard held every field, so whoever runs the Youth Group had to scroll
past the Iqamah times to change a registration link. Now:

| Portal | Edits |
|---|---|
| **Main Website** `/dashboard/main` | Iqamah times, Friday khateebs, announcement banner, events, contact and social, donate link |
| **Sunday School** `/dashboard/school` | School year, session Zuhr/Asr, both admissions date tables, SunWeb parent and teacher links |
| **Youth Group** `/dashboard/youth` | Youth events, registration heading and blurb, registration form / honor code / Instagram / Linktree URLs |

`/dashboard` is a chooser. Shared plumbing (types, the load-and-publish hook,
the shell, the form primitives) lives in `app/portal.tsx`, so all three read and
write the same `content.json` and cannot drift apart. Splitting by audience is a
navigation decision, not a storage one.

### New on the site side
`content.json` gains a `youth` block (registration heading, blurb, and the four
outside links) and two `sundaySchool` keys for the SunWeb portal URLs. Bound in
the pages via `data-youth`, `data-youth-link` and `data-school-link`, rendered
by `content.js`. A blank value is ignored rather than published, so clearing a
field falls back to what is in the page instead of emptying it.

### Open
- **The site repo has unpushed commits.** The portal reads `content.json` from
  GitHub, so the new Youth and School fields show empty until those land. That
  push is Taymour's call.

## Event flyer sizing fix, ASL accessibility announcement — 11-12 September 2026

### Flyer cards no longer stretch to fill the row
A single event fills its whole grid row (`.events-grid` uses `auto-fit`, which
collapses unused tracks and lets the occupied one expand to 1fr). With a flyer
image inside, that meant a 1200px-wide card holding a 416px-wide poster, about
400px of dead space down each side, measured on the youth page after the first
real upload (a 1080x1350 poster rendering at 1200x621 overall).

`.event-card:has(.event-card__flyer)` now caps at 340px and centres itself via
`margin-inline: auto`. One rule, since content.js renders identical markup for
the homepage, Calendar, and Youth widgets. Also removed `events-grid--flyers`'s
`auto-fill` override on the Calendar page: it predated the card-level fix and
was actively wrong for a lone item, reserving empty tracks that docked the card
in the leftmost column instead of centring it.

### Accessibility page: real ASL initiative content added
Taymour supplied ICB's official flyer announcing ASL interpretation for
Jumu'ah Khutbas, starting December 27 (year inferred as 2026 from context;
worth confirming). The page's MUHSEN section previously carried only a
generic paraphrase with no mention of this specific, dated program.

Added a highlighted announcement section (dark green, matching the
`.friday-card` / "Stay Updated" treatment elsewhere on the site) leading with
this real content, verbatim from the flyer: the ASL/Jumu'ah headline and
start date, ICB's actual partnership statement, a MUHSEN link, and the
accessibility contact email. The flyer graphic itself was not embedded (no
file was available to place in `images/`, and an accessibility page
specifically should not rely on a raster image as its substantive content
regardless); the real text now exists as accessible, readable HTML instead.

Caught and fixed in the same pass: the new card's `<h2>` inherited
`color: var(--gray-900)` from the sitewide heading rule (set directly on the
element, not just by inheritance from the dark card), rendering the title in
near-black on dark green until given an explicit white override, the same
fix already used on the Calendar page's "Stay Updated" card.

## Security fix: old tokens never got invalidated — 12 September 2026

Taymour reported switching between admin portals via the sidebar with no
password prompt. Real bug, but not in the current login flow: a fresh login
can never mint a multi-portal token today. It was that an **older** version
of this same auth system (before the lobby/two-stage model existed) minted
a single ADMIN_PASSWORD login straight into `[main, school, youth]`, and
tokens carry no version or expiry. Any token from that era, still
cryptographically valid under a signing secret that hadn't changed since,
was honored exactly like a current one, and the sidebar correctly (but
dangerously) trusted whatever scopes it carried.

Fixed in `icb-admin` two ways: `TOKEN_SECRET` was rotated, which instantly
invalidates every token issued before this fix (everyone needs to log in
again), and `scopesFromToken` now structurally rejects any token carrying
more than one real portal scope, independent of whether its signature
checks out, so this class of bug can't silently work again even if a future
change to the mint path allowed it. Verified against the live running
server, not just the isolated module: a token minted with the *current*
secret but carrying all three scopes still gets a 401.

**Lesson for next time:** a security fix to who a system will *issue*
credentials to says nothing about credentials it already issued. Anything
this happens to again should rotate the signing secret as part of the same
fix, not as an afterthought once a symptom is reported.

## New look, and portal coverage for the things that change — 20-22 September 2026

### The design language changed
Taymour called the site "too bland and boring" and pointed at the
`icb-wayland-prototype` folder. Tried on local servers first with nothing
committed, deliberately: colours, fonts, and card treatment were kept in
separate worktrees so any one of them could ship alone if he only liked one.

All three shipped. The palette moved to warm paper plus a forest green that is
lighter and more on brand than the prototype's near black (`--green-800:
#1A4530`), with brass accents. Newsreader for headings, Instrument Sans for
body, JetBrains Mono for the small uppercase labels. Cards took three attempts:
two were rejected outright before one built to feel like the original live site
landed. The background cream was then nudged closer to white on his note that
it read too off-white.

Font loading lived in `styles.css` during the trials, on purpose, so the daily
churn of the `?v=` line in 23 page heads could not cause merge conflicts
against the trial branches. It moved into the page heads at ship time, which is
where it belongs for production delivery.

The two trial worktrees were deleted afterwards at his request.

### Position holders are now editable, which was the real goal
He asked directly: "in all cases, admins should be able to update names of
positions and things from the portal because that changes somewhat frequently."
That closed the largest remaining gap.

| Now editable in the portal | Where it shows |
|---|---|
| Board, elected and appointed | About → Management |
| Committees and their leads | About → Management |
| School staff, all 20-odd across their tables | School page, bottom |
| School calendar dates, plus a show/hide toggle | School page, between timetable and admissions |
| Admissions status wording, both cards | School page |
| Curriculum section show/hide | School page |

`management` was added to the `main` scope in `lib/scopes.ts`. Committee leads
are typed as one comma-separated field and split into a `leads` array on the
way in, because that is how a person actually types two names. Adding a school
contact inherits the previous row's table heading, which is nearly always the
intent when entering several people into one group.

The contacts refactor was checked cell by cell against the original hardcoded
markup: all 45 rendered cells identical. Worth doing before handing a 20 person
roster to a renderer.

### School calendar: built empty and switched off
The old icbwayland.org had one, found by pulling `school/calendar.html` out of
the old nav scripts and reading the December 2022 Wayback snapshot: a plain two
column table, Date (Sunday) against School Calendar Event, about 21 rows.

Built to match, hidden by default, with the toggle and the row editor in the
portal so the school can switch it on when they have the year's dates. Admins
have since filled in 16 rows themselves, which is the whole point. Taymour
flagged he may want the other format later.

### Smaller fixes in the same stretch
- Social Committee leads are Seeme Moreira and Huma Najam.
- Every email address on the site is lowercase everywhere.
- The School page quick link "Event Calendar" is now "School Calendar", and its
  destination is a portal field (`sundaySchool.calendarUrl`).
- The Fidyah note came off the Donations page. It needs re-adding during
  Ramadan with a link of its own.
- The on-page jump dock was tried inline, rejected, and put back to floating,
  bottom left, with a link to every section.
- A phone icon on the Services page was silently using the Facebook glyph.
- Saved copies of the old site are now gitignored rather than sitting untracked.

### Two mistakes worth not repeating
**A rebase dropped a commit without saying so.** After `git pull --rebase`, the
`.gitignore` commit was simply gone; the reflog showed the rebase checking out
the new head and finishing without replaying it. Recovered by cherry-picking.
**Check `git log` and the file contents after a rebase, do not trust its output.**

**`npm run build` while the dev server is running breaks the dev server**, since
the production build overwrites `.next` underneath it. That is what produced the
"Cannot find module './948.js'" error Taymour reported. Use `npx tsc --noEmit`
to typecheck while the server is up.

### Open
- **`HOW-TO-UPDATE-THE-WEBSITE.md` is two sessions stale.** It still describes
  one dashboard with six sections. There are three portals now, and none of the
  sections added since 7 September are in it. Anyone handed that guide today
  would be reading about a portal that no longer exists.
- Body copy font sizes sprawl a little on the Contact and School pages.
- The rental pricing table is still outstanding from before this stretch.

## Phone pass, and a new homepage photo — 3 October 2026

### Why
Taymour noticed the two tabs on the Youth page stacking on his iPhone and asked
for a full pass. Every page, every tab and the open menu were loaded in a
headless browser at 360, 375, 393 and 430px, with a screenshot of each screen
and automatic checks for anything wider than the screen. That found 36 weak
points. 35 are fixed in the phone pass, and the last, a blurry homepage photo,
by replacing the photo.

Five of them hid information outright: board and school emails cut off at the
screen edge, a Committees tab ten screens long, three of seven prayer columns
missing from the Boston schedule, and a prayer bar that cut Isha in half and
never showed Jumu'ah.

### The pieces worth reusing
All of these live in `styles.css`. Reach for them before writing a new one.

| Class | What it does on a phone |
|---|---|
| `stack-table` | Each table row becomes a small card. A cell with `data-label` shows its label inline. Variants: `stack-table--titled` keeps the heading row, `contacts-table`, `action-table` (link becomes a button), `fee-table` |
| `prayer-table--compact` | Keeps a table of numbers as a table: less padding, short headings, fixed widths. Used for the seven-column monthly schedule |
| `iqamah-table`, `date-table` | Notes move under the prayer name; the date column sizes to its dates |
| `btn-group` | Buttons share a row, or all go full width. Never a short pill over a long one |
| `only-wide` / `only-narrow` | Swap a long label for a short one below 640px |
| `nowrap` | Keeps a time, year or verse number in one piece |
| `steps-grid`, `info-grid--tags`, `month-jump` | Numbered steps, title-only cards as tags, month shortcuts with real tap areas |
| `jump-fab` | The School page's Sections button, for screens too narrow for the side dock |

Two things are done in script because CSS cannot do them. `app.js` left-aligns
a centred paragraph once it wraps to four lines on a phone, skipping italic
verse quotes. The Calendar page adds `&mode=AGENDA` to the Google Calendar
address on narrow screens, before the frame loads.

### Checked before pushing
All 23 pages at 360, 393 and 1280px, every tab included: nothing wider than the
screen, no script errors, no missing files. The phone pages came out about 14
percent shorter overall. Taymour reviewed it on his own iPhone over Wi-Fi first.

### The photo
The homepage photo beside "Established 1979" is now a daytime, straight-on view
of the building (`images/icb-building-front.jpg`, 940px wide), cropped so the
tower stays centred in the 4:3 desktop frame and the 16:9 phone frame. It is
its own commit, so it can be reverted without touching the phone pass. The old
`icb-building-night.jpg` is no longer used but is still in `images/`.

### Mistakes worth not repeating
**A phone rule placed above the rule it overrides does nothing.** It happened
three times here: the footer columns, the About cards, and the gap between the
rental steps. Each looked right in the stylesheet and wrong in the browser. Put
a phone rule after what it overrides, or make its selector more specific, and
look at the result.

**Moving a block of CSS by script left a stray brace** that silently cancelled
the footer's copyright styles. Count the braces after any scripted edit to
`styles.css`.

**The sitemap generator lists folders that only exist on this computer.** It
globs every `index.html`, so with the saved old-site folder present it added
`/OG-website pages/` to the sitemap. Caught by reading the diff, and left out of
this push. Always read what a generator changed before committing it.

### Open
- **`tools/build-sitemap.py` should only list pages git tracks.** Until then,
  do not run it with the old-site copies in the folder. The sitemap is also
  missing College Scholarship, and Ramadan, which is switched off and unlinked,
  so leaving that one out may be right.
- **Confirm where the new homepage photo came from** with ICB.
- `HOW-TO-UPDATE-THE-WEBSITE.md` is still stale (see the entry above).
- Body text sizes still sprawl on Membership, School and Contact.
- Seen while reviewing, not fixed: two typos on the Funeral page ("emeregncy",
  "accomodate"); the School guidelines sentence points at curriculum documents
  "above" while that section is hidden; the Services page reuses the Rental
  page's intro; the homepage's empty events message mentions Facebook without
  linking it.

## Sitemap generator fixed — 7 October 2026

`tools/build-sitemap.py` built its list by reading the folder on disk, so it
listed anything with an `index.html`, including the saved copy of the old site
that only exists on Taymour's Mac. That was caught on 3 October and left out of
that push. Now:

- **It asks git which pages exist.** Only tracked pages are listed, so a
  reference folder or a prototype can never leak in. A new page has to be
  added with `git add` first, and the script names any page it skipped for
  that reason.
- **Pages with an on/off switch are left out while off.** `SWITCHED_PAGES`
  maps a page to its switch in `content.json`. Ramadan is the only one. While
  `ramadan.visible` is false the page is a placeholder that nothing links to,
  so it stays out. Once an admin switches it on, the menu links to it on every
  page and the next run of the script lists it. Taymour's call, 7 October.
- **Without git it refuses** rather than guess from the folder.

Tested in a throwaway clone against eight cases before running it for real:
the old-site copy present, a new page added and not added, Ramadan on,
`content.json` missing, a deleted page, and no git at all.

The regenerated sitemap has 21 addresses, up from 20. College Scholarship had
been missing since 13 September, and every date moved from 11 September to
3 October, when the phone pass touched every page. All 21 were opened on the
live site. This closes the first item under Open in the 3 October entry.

### Open
- **The site calls itself `icbwayland.org`, but the live site forwards that to
  `www.icbwayland.org`** with a temporary (307) redirect. Every page's
  canonical link, the sitemap and `robots.txt` use the first form. Search
  engines cope, but the two should agree. Either make `icbwayland.org` the
  primary domain in Vercel, or change `BASE` in the script and the canonical
  links to the `www` form. The Vercel setting is the smaller change.
- When Ramadan is switched on, run the script again so the page is listed.

## Iftar Sponsorship page — 8 November 2026

ICB's IT manager sent the Ramadan 2027 (1448 Hijrah) Saturday and Sunday iftars
sponsorship text and a PayPal button (`N88BMVVHP8BBW`). It now lives at
`/prayers/iftar-sponsorship/`, built like the other subpages: a green hero with
the year, title and opening sentence, then one wide card (the ask on green with
the homepage lattice, 6 iftars and $250 per sponsor as figures, and a gold
Donate button; the closing line, the verse and the Please note list on white),
then a Back to Prayers button. Wording is the IT manager's, word for word,
except "by clicking on the donation button" now reads "with the donation
button". The figures restate numbers already in the text.

Two ways in:
- **Prayers page:** a fourth card under the Iqamah times, styled like the other
  three, linking to the page. Four cards sit two by two (`cols-2`).
- **Homepage:** a ninth quick link, Iftar Sponsorship, with a crescent moon
  icon. `quicklinks--five` lays nine links out five over four on wide screens
  (a ten-column grid, the sixth link starting half a card in to centre the
  second row), three by three on tablets, and one list on phones.

Taymour first read "a fourth card" as the whole content on the Prayers page.
That version was built and compared in three layouts (four across, two by two,
full width below), then replaced by the card-plus-page he actually meant.

### The switch
`ramadan.showIftarSponsorship` in `content.json`, the only thing admins can
change here, set from a new **Iftar Sponsorship** toggle in the Main portal
(Taymour's call: nothing else editable for now). Anything marked
`data-iftar-when="on"` shows only while it is on, `"off"` only while it is off;
a missing switch counts as off. When off, the Prayers card and the quick link
disappear, the cards return to three across and the links to their old layout,
the page keeps its address but says sponsorship is not open, and
`tools/build-sitemap.py` leaves the page out. Both positions were tested in a
browser at desktop and phone width before pushing.

### Open
- **The new PayPal button could not be tested from here.** PayPal blocks
  automated browsers, the existing working buttons included. Taymour reviewed
  the page on his phone; a real tap on Donate is the check.
- Next Ramadan the year, the number of iftars, the amount and the button will
  change in the page's HTML, since only the switch is in the portal.

## Khutba in the prayer bar — 15 November 2026

Community members found the homepage bar confusing: it listed only "Jumu'ah
1:30 PM", so people read that as the time to arrive and missed the khutba at
1:00. The bar now shows **Khutba 1:00 PM** and **Jumu'ah 1:30 PM**, the same two
times as the Prayers page, set apart from the five daily prayers by a hairline
(`.prayer-time--khutbah`). The khutba time is the existing
`prayers.jumuah.khutbah` field admins already fill in, so nothing new to maintain.

**Fixed along the way:** between about 480 and 900px wide (tablets, small
laptops) the bar was a single row that scrolled sideways and hid most times
(only Fajr fully visible at 481px). The 3 October phone pass checked phones
and desktop but not that range. Now, up to 1080px (where the nav also switches
to the menu button), the label sits above the times in a seven-column row;
phones show four over three; just above 1080px the spacing tightens until the
one-row bar fits. Checked at 17 widths from 360 to 1920px, including the
longest possible times.

**Spelling:** Taymour chose "Khutba". The bar label and "Friday khutbas" on the
Calendar page changed, and the portal field now reads "Khutba Begins". The data
key stays `khutbah`, since renaming it would break the portal's saved content.

## Event links — 26 November 2026

Homepage and Calendar events can now have an optional link, like Youth events'
sign-up link. Two new optional fields per event in the Main portal: **Link**
(`linkUrl`) and **Button Text** (`linkLabel`, "Learn more" when blank, since a
homepage event might need Register, RSVP or Donate rather than Youth's fixed
"Sign up"). The button sits under the details and opens in a new tab.
`eventLink()` in `content.js` adds `https://` to a bare address such as
`tinyurl.com/...` (which `_escAttr` would otherwise turn into a dead `#`),
turns a bare email into `mailto:`, and shows no button for anything else.
Tested with all five kinds on the homepage, Calendar and a phone.

**Fixed along the way:** on phones the Thanksgiving event's text ran 42px past
the card's edge on the live site. A long web address typed into the details
could not wrap, and the card's `1fr` text column grew to fit it. The column is
now `minmax(0, 1fr)` and `.event-card__meta` wraps anywhere. Checked on every
page with event cards at 360, 393, 768 and 1280px, with and without a link.

### Open
- The live Thanksgiving event still has its registration link typed into the
  details. Admins can now move it into the Link field.

## Fundraiser page — 6 December 2026

ICB's IT manager sent the old site's Annual Fundraising Banquet page (Saturday,
April 3, 2027, 6:00–9:00 PM, keynote by Imam Suhaib Webb) and the PayPal cart
code for tickets. Taymour wasn't sure which section it belonged under, so it got
its own address, **/fundraiser/**, a **Fundraiser tab next to About** in the top
menu (his call), and a banner at the top of Support Us. The address stays the
same wherever it is linked from.

**Page:** the ask card (renamed from `.iftar-card` to `.ask-card`, shared with
Iftar Sponsorship; pixel-identical there). Green side: keynote, topic, a ticket
price list, and the old page's five buying steps. White side: PayPal's form and
cart. PayPal draws its form into the page (light DOM, styled by ID selectors),
so `.paypal-form` rules restyle it with `!important`, matched on ID prefixes so
a new PayPal button still gets them. PayPal's form also sells donations of $100
to $1,000; those options live in PayPal. If the form hasn't appeared after 8
seconds (blocked, PayPal down, wrong item ID) the page says so and gives the
fundraiser email.

**Portal (Main → Fundraiser), all of it editable:** an on/off switch (menu tab,
banner and page; off, the page says no fundraising event is scheduled), event
name, date, time, optional location, keynote speaker and optional link, optional
topic ("Topic to be announced" when blank), a list of tickets, the contact email,
and the PayPal item ID. Stored as `fundraiser` in content.json, owned by the main
scope. A ticket with an **early bird price and a "regular price starts" date**
shows the early price until that date and the regular price from then on, with
nobody editing anything on the day. What buyers pay is still set in PayPal.
The Support banner also hides itself the day after the event date.

**How it's wired:** `renderFundraiser()` and `startFundraiserForm()` in
`content.js` run first, before the rest of the page's rendering. PayPal's
`cart.js` is loaded by `content.js` (not a static tag) so the item ID can come
from the portal; the merchant ID stays in the page (`data-paypal-merchant`). If
content.json fails to load, the form still starts from the page's own IDs.
Sitemap includes /fundraiser/ only while the switch is on.

Also: the menu links sit a little closer together between 1081 and 1219px so ten
items fit beside the logo, and the portal's date boxes (Khateebs, Events and the
new ones) now share the text-box style instead of the browser default.

Tested: eleven content scenarios (today, March 14 and 15, banquet day, the day
after, switched off, every field changed, no speaker or tickets, content.json
failing, a wrong PayPal ID), menu fit at 1081 to 1440px, phones at 360 to 393px.
The portal section was checked in a throwaway local copy with no GitHub access.

### Open
- **Location** isn't on the old page; admins can add it in the portal.
- **Imam Suhaib Webb's link** on the old page went somewhere unknown; the field is there.
- **March 15:** the page switches to $100 by itself, but PayPal's price and its
  "Early Bird" option label must be changed in PayPal by the IT manager.
- **Human test:** add a ticket, open the cart, confirm PayPal shows it, close without paying.
