# Changelog

All notable changes to qrating are documented here.

The project follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security

- Backend: `express` 4.22.3, `body-parser` 1.20.9 (GHSA-27r3-jxmh-p828, high), `qs` 6.17.1, `joi` 17.13.9 (GHSA-4528-x5fx-h6hg, high), `nodemailer` 10.6.4, `vite` 7.3.8 (dev, high), `vitest` 4.1.12.
- Frontend: `vite` 6.4.6 (dev, high: GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-587h-7wmj-h5pm).
- Backend tests (463) and frontend tests (199) and build pass; `npm audit` for the backend reports 0 findings.

## [0.65.1] - 2026-10-09

### Security

- Backend: `proxy-addr` 2.0.8 (GHSA-jqcg-44mw-7w3h, critical). Express decides with it which proxy hop to trust; an IPv4-mapped IPv6 address could pass as part of a trusted subnet and set the client address that the rate limits count.
- Frontend: `source-map-js` 1.2.2 (GHSA-68fv-2mgg-jv7q, high, a slow parse of crafted source maps in the build tools).

Both advisories appeared on 09.10.2026; the dependency audit of the CI stopped release 0.65.0, which was not deployed.

## [0.65.0] - 2026-10-09

### Security

- A cell of a CSV export that starts with `=`, `+`, `-`, `@`, a tab or a carriage return gets an apostrophe in front, so a spreadsheet shows it as text. This holds for the feedback export and the newsletter export, the header row included, whose cells stand in quotes like all others. The characters come from `CSV_FORMULA_START_CHARACTERS`. The XLSX export writes every cell as a text cell and keeps its content exactly.
- `/health/ready` answers a failing database with HTTP 503, a general message and a reference (`Fehlerkennung`). The details of the error stand in the backend log under that reference.

### Added

- `CSV_FORMULA_START_CHARACTERS` with the characters that make a spreadsheet read a cell as a formula: single characters with a space between them, `\t`, `\r` and `\n` for the tab, the carriage return and the line feed. Default `= + - @ \t \r`, allowed are up to 32 punctuation, symbol or control characters.

### Fixed

- The XLSX export names the columns after `Z` as `AA`, `AB` and onwards, so every cell of a sheet with more than 26 columns has a valid reference.

### Changed

- The CI workflow uses `actions/checkout` 7.0.1, `actions/setup-node` 7.0.0, `docker/setup-buildx-action` 4.4.1 and `docker/build-push-action` 7.4.0, each pinned to the commit of its release (#7).

### Tests

- New tests cover the apostrophe in both CSV exports and in the header row, other start characters than the default, the setting and its messages, the readiness check with a failing database, and the column names of a sheet with 30 columns.

## [0.64.1] - 2026-10-05

### Security

- Development tools: `vitest` 4.1.11 in backend and frontend, which brings `@vitest/mocker` 4.1.11 (GHSA-82fw-gwwq-j7x9). The backend keeps `vite` 7.3.6 and the frontend `vite` 6.4.3; the production dependencies stay as they were.
- The CI workflow names every GitHub Action by the full commit SHA of its release, with the version in a comment behind it.
- A cell of the XLSX export carries the characters XML 1.0 allows, and its five XML special characters become entities in one pass.
- The frontend logs an unreachable API with a fixed format string; the address of the API travels as a value.

### Added

- Backend and frontend images carry a Docker health check. The backend counts as healthy while `/health/ready` answers on the port of `PORT`, the frontend while nginx serves the start page. `docker compose ps` shows the state; a Compose override file sets another timing under `healthcheck:`.

### Changed

- The backend image installs its packages in `WORKDIR /app/backend`.

### Tests

- New tests cover the cells of the XLSX export, the quoting of the CSV export, the content type of every download and the log line of an unreachable API. The smoke test waits until both images report healthy.

## [0.64.0] - 2026-10-05

### Security

- The public pages (guest page, page of an organization, website, privacy page, event status) take `PAGE_RATE_LIMIT_MAX` calls per address within `RATE_LIMIT_WINDOW_MS`, by default 300. Only answered calls count as scans on the guest page.
- Confirming a second factor runs behind the limit for sign-in attempts (`AUTH_RATE_LIMIT_MAX`), as switching it off does, and for both the limit comes before the session check.
- Saving the newsletter connection cuts the slashes at the end of the API address in one pass.
- Stored secrets are decrypted with the full 128-bit authentication tag of AES-GCM, and a shortened tag is refused. Values stored before keep working.
- The log line of an unexpected server error carries the path of the request as a value.
- The key of a guest visit comes from `crypto.randomUUID` or `crypto.getRandomValues`. A browser without either source stores its vote with the form at the end.
- Backend and frontend run as unprivileged users of their images, `node` (UID 1000) and `nginx`. Installations that store Pretix images locally give the backend that folder once with `sudo chown -R 1000:1000 storage`; `scripts/quickstart.sh` does it for new installations.
- Development tools with known advisories are updated: `vitest` 3.2.6 in the backend, which brings `vite` 7.3.6, and `concurrently` 9.2.4 in the root, which brings `shell-quote` 1.9.0. The production dependencies stay as they were.

### Added

- `PAGE_RATE_LIMIT_MAX` for the public pages, see above.

### Tests

- New tests cover the limit of the public pages, the limit of the 2FA confirmation, a long run of slashes in the newsletter address, the tag length of stored secrets, the log line of a path with format characters and the source of the visit key.

## [0.63.0] - 2026-09-29

### Added

- Settings for values that were fixed in the code: `PASSWORD_HASH_COST` (work factor of bcrypt, default 12); `SPAM_SCORE_HONEYPOT`, `SPAM_SCORE_TOO_FAST` and `SPAM_SUSPICIOUS_SCORE` (80, 20 and 20 points); `ANTI_SPAM_MIN_SECONDS_DEFAULT` and `ANTI_SPAM_MIN_SECONDS_MAX` for the minimum time from opening a form to sending it (3 and 60 seconds); `PROGRESS_RATE_LIMIT_MAX` for the step reports of the guest page (600 per address and window; before, the limit was `RATE_LIMIT_MAX` times 20, at least 200); `DEFAULT_TIMEZONE` for new events without a time zone and for times that belong to no event (`Europe/Berlin`); `FAILED_JOB_HISTORY_DAYS`, after which failed background jobs leave the list (90 days).
- The invitation page shows the organization, the role and the address before the person chooses a password, and fills in the name the owner gave (`POST /admin/accept-invite/preview`).

### Changed

- An invitation needs a role chosen on purpose: the form starts without one, and the API answers HTTP 400 without it. Without a name the person is called by the start of the address.
- `PASSWORD_MIN_LENGTH` allows up to 72, and a new password has at most 72 bytes, as many as bcrypt reads. A longer one is refused with a message; the forms check it before sending.
- A place for a single event shows its real address, the link of the event with `?source=`.
- The admin area takes its breakpoint for phones from the Tailwind screens and the address of the admin area from one constant.

### Fixed

- A scan over `/f/<organization>/<short name>` counts for the same QR place as the vote of that guest. With a place for all events and a place for the running event under one short name, the scan went to either of them.
- A place for all events belongs to no event: the API refuses an event for it, and `active` of a new place takes true or false only.
- A vote that arrives while its QR place is being deleted is stored under the short name. Before, the guest saw an error.
- Deleting a QR place finds its votes, visits and counted days by an index (migration 038).
- A new event with an empty round length takes the length of its organization; before, it got zero days. A time zone or a start of the round that qrating does not know is refused with a message.
- Deletion runs keep their interval when `JOB_HISTORY_DAYS` is shorter than `RETENTION_INTERVAL_HOURS`, and failed background jobs leave the list after `FAILED_JOB_HISTORY_DAYS`.
- The minimum time before sending a form stays within its bounds, and the trap field switches with true or false only.
- A reading of the account that started while a look was being saved leaves the new look in place.
- The sign-in announces why a session ended to screen readers. A request that a layer in front of qrating refuses while the session is valid leads to a message on the page; before, the page reloaded in a loop. Signing out on purpose shows no reason on the sign-in.
- The first setup shows a wrong setup code at its field and leads to the sign-in when somebody else finished the setup meanwhile. Forms whose password rules fail to load say so.
- Picking coming events stops at `UPCOMING_EVENTS_MAX` and says so.
- Long links in notices and hints break on phones.
- Pages before the sign-in carry their own title in the browser tab.
- A callback whose guest left a concern and no comment says where the concern is.
- The smoke test reads the organization slug and the cookie name from the settings of the backend.

### Security

- Unlocking a plan checks the platform role before it reads the request.

### Tests

- A completeness test sends a support account to every admin route that writes; each one refuses it, except the routes that serve every account, listed with their reason.

## [0.62.0] - 2026-09-29

### Changed

- The admin area offers each role what it may do. Roles below event manager see the questions and settings of an event, new events, the guest page, the wallboard settings, the connections and the plan without controls, or with one sentence who changes them; no page loads with a refusal any more. A person without an assigned event reads that and who assigns events.
- The team page: invitations, roles and access belong to owners, the assignments to event managers and above. A role changes with its own save button. Deactivating and withdrawing an invitation ask first, the focus moves into the question and back. A withdrawn or expired invitation says so and offers a new one, and the last active owner is locked with a note. On a plan without teams the invitation panel says so before anyone fills it in.
- Alert channels for the whole organization or for other people belong to event managers and above; a lower role creates channels for itself.
- QR places: renaming and deleting keep the focus where the person works, a problem stands at the field it belongs to, a list or numbers that fail to load say so, and the question before deleting says what happens to printed codes and their short name.

### Added

- `UPCOMING_EVENTS_AUTO_COUNT` sets how many coming events the page after a rating shows while none are picked by hand (default 3), `ORGANIZATION_PAGE_UPCOMING_COUNT` how many the page of an organization lists (default 5).

### Fixed

- Hand-picked coming events show up to `UPCOMING_EVENTS_MAX`. Before, the guest page cut them at three, whatever the setting said.
- Short names that the guest page uses for its own ways in (`event`, `dynamic`, `preview` and the like) are refused for QR places, with a message.
- Rows of the QR numbers without a place carry the same names as the voices, and two rows with the same short name stay apart.

## [0.61.0] - 2026-09-29

### Security

- Links to reset a password and invitations travel over a mail server of the installation only (`SYSTEM_SMTP_HOST`, `SYSTEM_SMTP_PORT`, `SYSTEM_SMTP_SECURE`, `SYSTEM_SMTP_USER`, `SYSTEM_SMTP_PASSWORD`, `SYSTEM_MAIL_FROM`). Before, they went over the mail server an organization enters itself, so an admin who ran that one could read the reset links of owners and take accounts without a second factor over. Without a mail server of the installation, an invitation link shows up for the owner who invited, and `docker compose exec backend node src/cli/reset-link.js <address>` creates a reset link; the log names that command (`RESET_LINK_COMMAND`).
- The answer to a reset request never carries the link. Before, every installation without `NODE_ENV=production` handed it to whoever asked. Reset links go to accounts in use only; an invited person takes up the invitation.
- A deactivation ends the sessions of an account for good. Before, switching the account on again made its old cookies valid again.
- Plans and overrides belong to the platform role alone, and `BILLING_ADMIN_EMAILS` is gone: an owner could invite a listed address that had no account yet and take that invitation up himself.
- Deletion periods and the details of the privacy page belong to admins and owners; event managers keep the name and the links of the organization.
- With `NODE_ENV=production` the backend refuses missing, short or example values for `SESSION_SECRET` and `PRETIX_TOKEN_SECRET`. `docker-compose.yml` carries no example secrets any more.
- An owner demoted by another owner in the same moment no longer changes the team with the rights read before.
- A withdrawn invitation stays withdrawn: the account switches on only through a new invitation the person takes up.

### Fixed

- The deletion run removes callback numbers on time in every case: at the date the privacy page named when the number was left, or earlier after a shorter period. A stored period outside the bounds counts as the nearest bound, and the privacy page names that one. Before, such a period skipped all callback numbers, expired ones included.
- A shorter deletion period asks before it is saved and says what the next deletion run removes.
- Every role sets up two-factor authentication for its own account under Einstellungen → Sicherheit. Before, only admins saw it.
- A deletion run that fails names the part in plain words; the database message goes to the log.
- An invalid setting stops the start with the message alone, without a stack trace.
- Messages for a deactivated account name the owner who can switch it on again.

### Changed

- The organization page shows the fields a role may not change as read-only, with a note who can.
- Version bumped to `0.61.0`.

## [0.60.0] - 2026-09-29

### Added

- QR places can be renamed and deleted in the admin area, under **QR & Aushang → QR-Plätze verwalten**. A new name keeps the address of printed codes. Deleting asks first and says what stays: votes and scans keep the name of the place, and printed codes still lead to the guest page, counting without a place. Roles below event manager see the places without these actions.
- `QR_SOURCE_LABEL_MAX_LENGTH` and `QR_SOURCE_SLUG_MAX_LENGTH` bound the name and the short name of a QR place; the admin area takes both from the account.
- `LOW_RATING_GRACE_MINUTES` sets how long the alert after a tap on one or two stars waits for the rest of the form, by default 30 minutes as before.

### Fixed

- A callback number stays as long as the privacy page said when the guest left it. Before, every number was deleted after 90 days, also where the organization keeps them longer.
- New organizations start with `RETENTION_PHONE_DEFAULT_DAYS` for callback numbers. Before, they always started with 90 days, whatever the setting said.
- Creating and renaming a QR place checks the name and the short name and answers with a message that names the rule: a name is needed, a short name takes lower-case letters, digits and hyphens, a short name that is taken is named, and a place is either for all events or for one event. Before, an empty name could be saved, and a short name that was taken ended in a general message.

### Changed

- Version bumped to `0.60.0`.

## [0.59.2] - 2026-09-29

### Fixed

- A vote keeps the name of the QR spot it came through when that QR source is deleted. The evaluation read the name through the link to the source, which the database empties on deletion, so such votes were listed as "Direkt". Deleting a source now writes its current name onto its votes first, the way the counted days of the spot already keep theirs (migration `037`). The handover to the newsletter system names the spot the same way.
- A vote through a code whose short name belongs to no QR source shows that short name as its place in the evaluation.

### Changed

- Version bumped to `0.59.2`.

## [0.59.1] - 2026-09-29

### Fixed

- The end-to-end smoke test fetches the setup code from the backend before the first setup. It also checks that the public pages lead to the open setup, that a wrong code is refused, and that the setup closes with the first account.

### Changed

- A test keeps sessions from before 0.59.0 working: they carry no session version and count as version 0 until they expire.
- Version bumped to `0.59.1`.

## [0.59.0] - 2026-09-29

### Security

- The first setup asks for a setup code that only the operator can read. While no account exists, the backend writes a fresh code to its log at every start, and `docker compose exec backend node src/cli/setup-code.js` shows a new one. Before, whoever reached a freshly started installation first could create its first account and with it the platform role. Once an account exists, both setup routes answer 404; while the setup is open, the website and the guest pages lead to it (migration `034`).
- An owner can no longer take over another account of the organization. Setting an account back to "invited" and inviting its address again used to hand the owner a link that replaced the password, the platform account included. "Invited" now comes from an invitation alone, and a new invitation renews only one that nobody took up.
- Team changes follow rules: nobody changes their own role or access, the last active owner of an organization stays, a platform account answers to the platform role only, and invitations and changes of role, access and name are written to the audit log.
- A new password, set through a reset link or an invitation, ends every session signed before it (migration `035`).
- The mail server belongs to admins; forms, questions, texts of the guest page, QR sources, event settings and Pretix connections belong to event managers and above. Before, every role could change them, and whoever changed the mail server could read the password reset links of the organization.
- Texts, QR sources and callback cases refuse the ids of another organization, and a failed Pretix sync writes its note only to a connection of its own organization.
- A visit of a platform admin to an organization that was removed ends with a message; `/admin/me` answered 500 there.

### Fixed

- A deletion period beyond the calendar no longer stops the deletion run of the whole organization. Periods lie between `RETENTION_MIN_DAYS` and `RETENTION_MAX_DAYS`, each deletion runs for itself, and the job names what failed.
- The deletion run starts once per `RETENTION_INTERVAL_HOURS`. Before, it started again right after the last one had finished, about once a minute per organization. Finished jobs leave the list after `JOB_HISTORY_DAYS`.
- The wallboard shows numbers only. Its quotes could only come from requests built by hand, since the guest page never asks for consent to be quoted.
- A session that ends in the middle of work leads to the sign-in with its reason, and a failure while reading the own account shows up on the page.
- A wrong password or code when switching off 2FA counts as an input error and keeps the session.
- The look chosen last is the one the account keeps, also when an older reading of the account arrives later; an older failed choice stays quiet.
- After a password reset or an invitation, the step for the second factor offers the way to the sign-in.
- Sign-in and password reset find an address typed with spaces or capitals.
- A platform admin reads and unlocks plans whatever role the account holds at home.
- New organizations get no example addresses, and migration `036` clears the untouched example addresses of earlier releases; guests could be sent to an example ticket shop.
- The feedback round of an event takes whole days and hours from 0 up to `FEEDBACK_WINDOW_MAX_DAYS` and `FEEDBACK_WINDOW_MAX_HOURS`.

### Changed

- Every value that shapes what qrating does is a setting with a default and bounds in `backend/src/config/env.js`: sessions, sign-in limits, password length, validity of invitations and reset links, deletion periods, job intervals, list lengths, the reload of the wallboard, upcoming events and the defaults of new organizations. A value outside its bounds stops the start with a message that names it. `docker-compose.yml` passes each one on; the README and `.env.example` list them all.
- The account behind a session is read once per request, however many routers ask.
- Version bumped to `0.59.0`.

## [0.58.4] - 2026-09-22

### Security

- A changed role applies from the next request on. The session cookie carried the role of the moment of sign-in, so a person an owner set from admin to support kept admin rights until the cookie expired; every admin request now takes the role from the account.
- A visit of a platform admin to another tenant ends once the platform role is taken away, and a session ends when its account belongs to another organization than the one it signed in to.

### Changed

- Version bumped to `0.58.4`.

## [0.58.3] - 2026-09-22

### Security

- Disabling an account ends its sessions at once. Every admin request now reads the status of the account behind the session cookie; a disabled account, one set back to invited and a deleted one get 401 with the reason, and the cookie is cleared. Before, a signed cookie stayed valid for up to twelve hours after the account was switched off.

### Changed

- Version bumped to `0.58.3`.

## [0.58.2] - 2026-09-22

### Security

- Every role reaches only the events of its own organization. The check behind the evaluation, the QR numbers, the image cache, the report mail, forms and callbacks let an owner, admin or event manager of one tenant read another tenant's event whose id they knew, the guests' texts included; such an event now answers with 404. The report job checks the organization as well.
- An invitation no longer takes over an existing account. It renews an open invitation of the same organization; for an address that belongs to an account in use, or to any account of another organization, it answers 409 and leaves the account as it is. Before, the owner of a tenant on Business could invite the address of any account, the platform account included, and sign in with it.
- An account with a second factor gets no session from a password reset link or an invitation alone. Both end at the code from the app, like the sign-in.
- A disabled platform account keeps no rights over plans, even while an older session cookie of it is still valid.

### Fixed

- Saving the status, the image or the upcoming events of an event keeps its end and the hours of its round. Before, each of these saves emptied both.
- Retention periods take whole days from 1 on. A negative period or zero, sent past the form, would have let the next deletion run take all feedback. An empty field for callback numbers is refused; the privacy page names the 90 days the deletion job uses.
- The wallboard quotes a guest only when the guest agreed to be quoted.
- Pages that need the list of events say why it failed and offer to load it again. Before, they said there was no event yet and offered to create one.
- Signing out opens a fresh page, so the next account on the same device sees nothing of the previous one. A failed sign-out says so.
- A failure while loading the own account is shown with its reason; only an ended session leads back to the sign-in.
- Choices of a look are saved in order, so the last click is the one the account keeps. A failed save returns to the look the account keeps and names it.
- An address with a broken percent sign opens the overview; before, the page stayed blank.
- After a switch of events, the evaluation and the wallboard show no figures of the event before.
- The search of the look Kommandozeile closes with Escape wherever the focus sits, keeps Tab inside, and returns the focus on closing; the digits for the tabs wait while it is open. On a Mac it opens with Cmd K, and Ctrl K stays with the text fields.
- The drawer on a phone closes with the back button and when the screen turns wide.
- Saving one text of the guest page keeps what was typed into the others.
- The assignments of the team belong to the event they were loaded for, so a quick switch never saves the ticks of one event into another.
- The platform pages wait for the account before they show anything.
- Error messages name the current places of the admin area, such as Plattform → Tarife and Einstellungen → Verbindungen.

### Changed

- Migration `033` adds indexes for the answers of a vote, the questions of a form and the forms of an event, which the evaluation, the callbacks and the wallboard look up.
- `PATCH /api/admin/me/preferences` without `adminTheme` leaves the chosen look as it is.
- Version bumped to `0.58.2`.

## [0.58.1] - 2026-09-22

### Security

- Only platform admins change the product website. The admin area had shown the page to the platform role alone, while `PATCH /api/admin/site-content` still accepted every admin and owner of a tenant; the server now answers them with 403.

### Changed

- A refused change of plans tells the account to ask a platform admin. The previous text sent it to a place under Mandanten where the role cannot be given.
- Version bumped to `0.58.1`.

## [0.58.0] - 2026-09-21

### Added

- Ten looks for the admin area. Each person picks one under **Einstellungen → Darstellung**: Bändchen, Einlassliste, Mischpult, Ablaufplan, Eintrittskarte, Kommandozeile, Posteingang, Plakat, Schwarzlicht and Tabellenwerk. They differ in colours, type, the frame around the pages and the arrangement of the evaluation, and they share every function. The choice is stored with the account (migration `032`, `PATCH /api/admin/me/preferences`) and follows it to every device; a look loads its fonts only while it is in use.
- The look Kommandozeile finds events, pages and settings with Ctrl K. Words beside the names find a page by its content, such as "Pretix" or "Impressum".
- The evaluation lists every vote with everything the guest wrote, the answers to the open questions of the form included, together with the QR place and whether a callback is still open.
- The list of callbacks shows the answers to the open questions of the form as well. With the recommended template these were the only texts, and the list read "no text".
- `GET /api/admin/events?stats=1` carries the numbers of every event in one call: votes, average, stars only, open callbacks, questions, completion, scans and a small curve of the votes.

### Changed

- The admin area is built around the event. Evaluation, questions, QR codes with the print sheets, and the settings of an event are its four tabs, so an event is picked once. Low ratings are **Rückrufe** with an entry of their own and a counter; texts and look of the guest page form **Gästeseite**; organisation, team, alerts, connections, security, plan and design sit under **Einstellungen**; tenants, website and plans belong to the platform role.
- Every page has its own address, and the addresses from before lead to the page that took over their content.
- Pages are denser: smaller headings, one row of figures, less room between the panels.
- The settings of the wallboard sit on the wallboard. The evaluation draws its bars itself, and the chart library is removed from the frontend.
- Version bumped to `0.58.0`.

### Fixed

- Saving part of the organisation keeps the deletion periods of feedback and newsletter entries. A save that left them out used to empty them, which means keeping the data forever.

## [0.57.0] - 2026-09-21

### Added

- A tap on a star is a vote. It is stored the moment it happens, so a guest who stops right after it has still been counted; the form sent at the end completes that very vote instead of adding a second one. The evaluation says how many votes went no further than the stars.
- A low tap reaches the organizer even if the guest leaves at once. The alert waits half an hour, so a callback number left in the meantime travels with it, and it reads the stars when it runs: a guest who raises them to four sets off nothing.
- Under the stars the page says what the first step costs: "Ein Tipp reicht. Alles danach ist freiwillig." An unknown effort keeps people from starting.
- A text slot for a thank-you shown above the question — a presale code, for instance. A gift given before the ask works two to three times as well as one promised for after it. It is empty until the organizer fills it and hangs on nothing, least of all the newsletter.

### Changed

- The line under the question opens with thanks: "Schön, dass du da warst."
- The progress bar is one bar that moves fast early and slowly late; an even bar does not reduce drop-offs, one that starts slowly adds to them. The count "2/6" is gone from the top, screen readers still hear the step.
- The privacy page says that the stars are stored the moment they are tapped.
- Version bumped to `0.57.0`.

## [0.56.1] - 2026-09-21

### Reverted

- The early loading of the guest page from 0.56.0 is taken out again. Measured side by side against 0.55.0, seven runs each under identical conditions, it did not help and partly hurt: on a weak network (400 ms, 400 kbit/s) the stars appeared after 4.6 seconds instead of 3.7, on 3G there was no difference. On a narrow line every file loaded in parallel takes bandwidth from the base bundle, and nothing appears before that bundle has arrived. On 3G the stars already stand after about 1.2 seconds.
- Version bumped to `0.56.1`.

## [0.56.0] - 2026-09-21

### Changed

- The guest page reaches its stars sooner on a weak phone network. It used to wait on three steps in a row: the base bundle, then the guest parts, then the question to the server. The question to the server now starts from the page itself before any bundle has arrived, and the guest parts load alongside the base bundle. The website and the admin area load nothing extra.
- A visit still sends exactly one request for its event, so it still counts as one scan. A test holds the early request and the one in the bundle to the same address.
- Version bumped to `0.56.0`.

## [0.55.0] - 2026-09-21

### Changed

- The recommended template is now three questions instead of six and is called "Höhepunkt und Schluss". It follows the research on how experiences are remembered: an evening is judged by its most intense moment and by its end, hardly by its length (the peak-end rule, Fredrickson and Kahneman, confirmed by a meta-analysis of 174 effect sizes). It asks about exactly those two, plus the one thing to change first, instead of walking through music, entry and bar one by one.
- The reasons behind it: every further question lowers the care taken over all the following ones (satisficing), one good question measures a concrete thing as well as several (Bergkvist and Rossiter), and specific questions asked before the overall rating would colour it (Schwarz, Strack and Mai) — the stars of the guest page stay first.
- Version bumped to `0.55.0`.

## [0.54.1] - 2026-09-21

### Fixed

- Picking an event that came from the ticket shop answered "Wähle links ein Event" and went no further. Events created by hand carry an empty set of questions, events from the sync carry none at all, and the page only knew the first case. Both now show what the event can start from, and one click creates the questions either way.
- Version bumped to `0.54.1`.

## [0.54.0] - 2026-09-21

### Added

- A notification channel can belong to the whole organization. Such a channel reaches every event of that organization and writes to the address in its own config, so an organization owns its alerting while its own accounts are still being set up. A channel of a person keeps its meaning and reaches the events that person is assigned to.
- The form for a channel asks who it belongs to and offers the whole organization beside the people of the organization. The list of channels names the owner, or the organization.

### Fixed

- Creating a notification channel while working inside another organization put an account of the own organization on it. A named account now has to belong to the organization being worked in, and whoever works there without an account of their own leaves the channel to the organization. Channels that already carried an account of another organization became channels of the organization they alert for, so the alerting continues unchanged.
- The alerting reads the channels of the organization the event belongs to. A channel of another organization stays out of it, even when its owner is on the team of that event.
- Event assignments follow the same rule: a request naming an account of another organization is answered with a message that says so, and assignments that already pointed across organizations are gone.
- A mail channel without a recipient says which entry is missing and what belongs in it.
- Version bumped to `0.54.0`.

## [0.53.0] - 2026-09-21

### Added

- A template built on questionnaire research: every step of every scale is named in words, one thing is asked per question, the two open questions stand at the end, and nothing is compulsory. It replaces the recommendation scale of bare numbers with a question about coming back, which is an action rather than an opinion.

### Changed

- The page is called "Fragen" and carries one idea: an event has its questions. The fork between "save as a reusable template" and "attach to an event" is gone, and so is the second creation path beside it. Pick an event, see its questions; an event without questions shows what it can start from, and one click fills them in.
- A template now fills the question set an event already carries instead of putting a second one beside it. Two sets on one event made the guest page show the questions of both.
- Saved question sets moved out of the way into a section that stays closed. They are starting points, not a thing to manage.
- The old address `/admin/formulare` leads to the renamed page.
- Version bumped to `0.53.0`.

## [0.52.1] - 2026-09-21

### Fixed

- Deleting a QR source could fail with "Diese Angabe ist schon vergeben, zum Beispiel ein Name, eine E-Mail-Adresse oder ein Kurzname", and the source stayed. The counted days of a spot pointed at their source, the pointer was emptied when the source went away, and the index treats two empty pointers as one row. A spot that had been scanned once before anyone created its source therefore had two days that collided the moment the source was deleted. QR sources can be deleted again.
- The counted days now stay when their source goes. A scan is recorded in those numbers and nowhere else, so an event would have ended up with fewer scans than answers. Each counted day carries the name of its spot along, and the QR source report still names the spot after the source is gone -- the numbers from before and after its creation appear as one line.
- Version bumped to `0.52.1`.

## [0.52.0] - 2026-09-21

### Changed

- The question editor was rebuilt. One card per question, and the collapsed card says what the server holds, so it can no longer show an unsaved change as if it were saved. Opening a card turns it into the editor.
- Changes save themselves shortly after they are typed, and the editor says which state it is in: saving, saved, or not saved.
- Questions are moved with buttons and, on a pointer, by dragging. The position number is gone; the whole new order travels to the server in one request.
- Every answer of a choice question has its own row with add, move and remove. An empty answer, a duplicate and a list of only one are named at the question and never leave the browser.
- Deleting a question asks first.
- Every field carries a visible label, and the internal key sits behind "Technisches anzeigen" instead of between the question and its answers.
- The preview beside the list shows the real guest page of the question that is open — the same component the guests use, so it cannot drift away from it. It is usable, and nothing it collects is stored.
- Version bumped to `0.52.0`.

### Fixed

- A question whose type the editor does not know keeps that type instead of quietly becoming a short answer on the next save. Card and dropdown both name it and say how guests will see it.
- Icon buttons in the editor are large enough to hit on a phone, and on a small screen the questions stand above the templates instead of below thirteen of them.

## [0.51.1] - 2026-09-20

### Fixed

- Asking for the report of an event while working inside another tenant answered "this user account no longer exists". The account of a platform administrator lives in its home organization, and the check looked for it in the tenant being visited. The report now reaches the person who asked for it, while every other account still has to belong to the tenant.
- Version bumped to `0.51.1`.

## [0.51.0] - 2026-09-19

### Added

- Every page of the admin area has its own address: `/admin/auswertung`, `/admin/events`, `/admin/qr` and so on. A link leads straight to the page, the back and forward buttons of the browser walk through it, and a reload stays where it was.
- The evaluation and the QR page keep the chosen event in the address, so a link points at exactly that evaluation.

### Changed

- An address that names no page shows the dashboard and corrects itself, rather than leaving an address that contradicts the page. The same happens for an event that no longer exists.
- Links the website already sends, `/admin?plan` and `/admin?billing`, keep working and land on `/admin/plan`.
- Version bumped to `0.51.0`.

## [0.50.0] - 2026-09-19

### Added

- The evaluation lists the visits that gave something and never sent it off: the stars, the answers of the form in its own words, the free text, the step they stopped on and when that was.
- What a guest has answered travels with every step and once more when they leave the page, so the answer of the step someone stops on is there too.

### Changed

- The privacy page says that answers are kept even when a rating is abandoned, why, and that the callback number, the request and the email address stay out of it. Those three are dropped by the server, whatever a page sends.
- Version bumped to `0.50.0`.

## [0.49.0] - 2026-09-19

### Added

- The admin area carries a real navigation drawer on a phone: a header with the name of the current page, a menu that slides in over the page, and a dark backdrop. It closes on the backdrop, on Escape and on picking an entry, and the keyboard lands back on the button it came from.

### Changed

- The pile of nineteen buttons that used to sit above every admin page on a phone is gone. The pages themselves start at the top of the screen again.
- The list of admin pages lives in one place, so a new page is added once and appears in the sidebar, in the drawer and in the header title.
- Version bumped to `0.49.0`.

## [0.48.0] - 2026-09-19

### Added

- The evaluation of an event shows the whole way from the scan to the sent form: how many people scanned during the round, how many opened the rating, where each guest stopped and how many sent something off.
- Scans that happen outside the round are counted and shown on their own: before the start and after the end, with the note that those guests never had a form in front of them.
- Each QR source names the same three numbers, so a spot that only ever gets scanned too early becomes visible.

### Fixed

- A scan of the tenant code before the round used to be counted nowhere at all, and an early scan of an event code landed on the counter that is meant to say "was there while it ran". Each phase now has its own counter.
- A scan after the round is recorded instead of being dropped.
- Version bumped to `0.48.0`.

## [0.47.0] - 2026-09-19

### Fixed

- The privacy page no longer claims a confirmation email that the software never sends, and it names the mail server once one is set up, because a callback number travels that way.
- The detailed text of a low-rating alert is built inside the mail branch instead of riding along in the message every channel sees.
- Deleting a notification channel no longer fails once a rating had been announced over two of them.
- The countdown stops its timer at zero instead of redrawing the page every second while it waits for the reload.
- Guest pages work on phones whose browser only knows the older way of watching the system setting. Before, such a phone showed a blank page after a scan.
- A failed decryption is logged and says what to do, and the poster on the waiting page no longer shows the organizer logo stretched across the top.
- Version bumped to `0.47.0`.

## [0.46.1] - 2026-09-18

### Fixed

- The flyer on the page before a round keeps its own shape. Filling the whole screen blew a wide flyer up until only two letters of its name were left.
- Version bumped to `0.46.1`.

## [0.46.0] - 2026-09-18

### Changed

- The page before a round is now carried by the flyer of the evening: it fills the screen and fades into the page before the first word. The picture used to sit in a small frame above the name.
- Version bumped to `0.46.0`.

## [0.45.2] - 2026-09-18

### Fixed

- Deleting an event failed once two low ratings had been announced over the same channel. The record of an announcement stayed behind without its rating, and two such leftovers collided. They now go with the rating they announced.
- Version bumped to `0.45.2`.

## [0.45.1] - 2026-09-18

### Fixed

- Times in an alert are written in the zone of the evening and the way people read them, instead of a raw timestamp in UTC.
- Version bumped to `0.45.1`.

## [0.45.0] - 2026-09-18

### Changed

- An alert about a low rating now says different things depending on where it goes. A push names no guest — stars, event, time. A mail carries the whole picture: callback number, request, the free-text answers and a link into the dashboard.
- Version bumped to `0.45.0`.

## [0.44.2] - 2026-09-18

### Fixed

- The alert about a low rating says "1 Stern" for a single star.
- Version bumped to `0.44.2`.

## [0.44.1] - 2026-09-18

### Fixed

- The picture on the waiting page stays whole. A flyer carries its date and its names at the edges, and the crop cut them off.
- Version bumped to `0.44.1`.

## [0.44.0] - 2026-09-18

### Added

- The picture of an event is visible on the waiting page instead of only blurred in the background, and every event in the list of what comes next carries its own as a small poster behind the date.
- Version bumped to `0.44.0`.

## [0.43.1] - 2026-09-18

### Changed

- The note about the makers sits in the middle under the page. It used to hang on the left edge below the content.
- Version bumped to `0.43.1`.

## [0.43.0] - 2026-09-18

### Changed

- Events that the organizer has not published yet stay off the guest pages. Until now an evening that was still under wraps in the ticket system appeared in the list of what comes next, without a date people could act on. An event of our own is unaffected, and so is the rating of a running event.
- Version bumped to `0.43.0`.

## [0.42.0] - 2026-09-18

### Changed

- The QR code takes far more room on every print sheet: it grew by about half, and the table card now stands upright with the code under the question. Headlines and spacing gave way for it, and every sheet still prints on one page.
- Version bumped to `0.42.0`.

## [0.41.0] - 2026-09-18

### Changed

- The newsletter step asks once. The separate second question fell away again; what a guest agrees to now stands in the consent text itself, so one yes covers tickets before they go public, prize draws and invitations.
- The wording of the step speaks about the evenings instead of about a newsletter.
- Version bumped to `0.41.0`.

## [0.40.0] - 2026-09-18

### Added

- The newsletter step asks a second question: whether a guest also wants presale starts, prize draws and evenings outside the open programme. The box starts empty, and the answer travels to the newsletter system in a field of its own, so a campaign can address exactly that audience.
- Public pages carry a privacy page under `/datenschutz/<slug>`. It is written from the settings of the organization: deletion periods, the connected newsletter system and the responsible party. While the responsible party is missing, the page says at the top that it is incomplete.
- Branding gained the three fields the privacy page names: responsible party, address and an email address for privacy requests.
- Version bumped to `0.40.0`.

## [0.39.1] - 2026-09-18

### Fixed

- The note about the makers now also appears on the page of an organization that waits for its next event. It used to travel with the event alone, so exactly that page stayed without it.
- The countdown says "1 Tag" on the last day.
- Version bumped to `0.39.1`.

## [0.39.0] - 2026-09-18

### Added

- The page before a round shows a countdown in days, hours, minutes and seconds. Once the last day is over the day segment drops out, and when the countdown reaches zero the page loads the rating by itself.
- Guest pages come in light and dark. They follow the system setting of the device, and a button walks through automatic, light and dark; the choice stays on that device.
- The note under a public page names both makers with their sign and links them.
- Version bumped to `0.39.0`.

## [0.38.0] - 2026-09-18

### Added

- A coming event carries a link to the ticket shop, and only while tickets can be bought: the sale has started, has not ended, and the shop is public. An event outside that window shows its date without a link.
- Every event can switch that link off, next to the settings for the pointer itself.
- Version bumped to `0.38.0`.

## [0.37.0] - 2026-09-18

### Added

- A print sheet for the organizer: it carries the dynamic code, leads to whatever event runs and names no single evening. An own headline fits on it.
- Four designs for the sheets: the classic one, a pure one with only the question and a large code, a poster with a coloured band, and a small card to cut out.
- The admin area picks the design under QR & Wallboard, and the print button of an event follows that choice.
- Version bumped to `0.37.0`.

## [0.36.0] - 2026-09-18

### Added

- A guest page that is scanned before its round shows what it will ask about: the event, its date and five quiet stars, plus the moment the rating opens.
- The page of an organization without an open round names the event that comes next and lists the ones after it, each with a link to the ticket shop.
- While a round runs the guest goes straight into the rating; the coming events appear after the feedback on the thank-you screen.
- Every event sets for itself whether that pointer appears and which events it names, with up to five chosen by hand.
- Version bumped to `0.36.0`.

## [0.35.0] - 2026-09-18

### Added

- Every QR code carries the qrating mark in its middle. The code is written with the highest error correction, so scanners read it as before; a test decodes a code with the mark to prove it.
- Public pages name where they come from: the guest page, the ticket stub and the print sheet carry a short note, and the website of the product says it in its footer.
- Both are switches under Branding, and the note of the website sits in the website content. An organization that wants neither switches them off.
- Version bumped to `0.35.0`.

## [0.34.1] - 2026-09-18

### Fixed

- The last line of the drop-off view said the name of the step the guest saw last instead of "Abgeschickt".
- Version bumped to `0.34.1`.

## [0.34.0] - 2026-09-18

### Added

- Every visit of a guest page is counted, and the flow reports the step it shows. The analytics of an event now answer two questions: how often did somebody open the page, and where did they stop.
- The admin area shows the visits, the submissions, the drop-outs, the completion rate and one line per step with how many got there and how many ended there.
- A visit keeps no personal data: address and browser are hashed, and the visits are deleted with the feedback of the organization.
- Version bumped to `0.34.0`.

## [0.33.1] - 2026-09-18

### Documentation

- The README describes a nightly backup that keeps fourteen days, reads the dump back before it counts as done, and leaves both files readable for root alone.
- Version bumped to `0.33.1`.

## [0.33.0] - 2026-09-18

### Changed

- People, roles and the responsibility for an event have their own area now: **Benutzer**. Until now they sat on the notifications page, where nobody looked for them.
- The notifications page keeps the personal channels and says where the people are.
- Version bumped to `0.33.0`.

## [0.32.0] - 2026-09-18

### Changed

- The status of an event decides again whether the guest page is open. A draft and a finished event collect no feedback any more, and the dynamic QR code skips them. Until now only an archived event was left out.
- The event card sets the status directly: draft, active, finished or archived. A status that does not exist is refused with a message that names the four.
- Version bumped to `0.32.0`.

## [0.31.0] - 2026-09-18

### Fixed

- The Pretix sync read only the first page of the event list, so an organizer with more events than fit on one page kept the rest out of qrating. The sync now follows every page, up to fifty, and ignores a next page that leaves the Pretix address.
- A newsletter opt-in stored the default consent sentence instead of the sentence the organization put on the guest page. The consent is stored the way the guest read it, in the language of the page, and the same goes for the contact text of a low rating and the thank-you.
- Version bumped to `0.31.0`.

## [0.30.1] - 2026-09-18

### Fixed

- Pretix answers with translated fields, and the place of an event arrived as JSON. Guest page, print sheet, report and notifications showed that JSON instead of the address. Every one of them reads the German text now, the sync stores it that way, and migration `018` cleans the places of events that were imported earlier.
- Version bumped to `0.30.1`.

## [0.30.0] - 2026-09-18

### Changed

- The event report as PDF has a layout now: a coloured header with event, date, place and organization, the key figures as cards, the ratings as a bar chart, the course of the evening, the own questions and the voices of the guests.
- The accent colour of the report comes from the organization settings, and every page carries a footer with the event, the moment of creation and the page number.
- Version bumped to `0.30.0`.

## [0.29.0] - 2026-09-18

### Security

- The libraries for sending mail, for validating input and for reading query strings are updated to versions without the known advisories. `npm audit --omit=dev` reports nothing for backend and frontend.
- Sending mail runs on the current major version of the mail library. A new test hands a mail with umlauts to a mail server of its own and reads back what arrived, so the library is checked instead of a mock.
- Version bumped to `0.29.0`.

## [0.28.0] - 2026-09-18

### Changed

- The way an entry came in names the QR source it was scanned from, for example `Bändchen` or `Bar`. Entries without a QR source keep the fallback value of the connection, by default `qrating`, and the connection can switch the QR source out of that field.
- Version bumped to `0.28.0`.

## [0.27.0] - 2026-09-18

### Added

- A second custom field goes to MailWizz with every entry: the way it came in, by default the tag `QUELLE` with the value `qrating`. Tag and value are part of the connection, and an empty value leaves the field out.
- Version bumped to `0.27.0`.

## [0.26.0] - 2026-09-18

### Added

- Newsletter connection to MailWizz per organization: API address, API key, list UID and the tag of the custom field that carries the event. The key is stored encrypted and never leaves the server again.
- Every newsletter opt-in goes to the list through the background worker. The subscriber carries the address and, in the configured custom field, the name of the event the entry came from, as Pretix wrote it. Events created by hand use their own name.
- A connection test asks MailWizz for the list, and open opt-ins from the time before the connection can be handed over afterwards. Failed handovers keep the reason of MailWizz at the entry.
- Version bumped to `0.26.0`.

## [0.25.0] - 2026-09-18

### Changed

- Downloads carry their event in the file name: event name, event date, what is inside and the moment of the download, for example `Hafenfest_2026-08-14_Feedback_geladen-2026-08-15-0930.csv`. Feedback export, table export, newsletter export and the report use the same pattern, and the report that arrives by e-mail is named the same way.
- Both dates follow the timezone of the event. Browsers that read RFC 5987 get the name with umlauts, all others a written-out variant without them.
- Version bumped to `0.25.0`.

## [0.24.0] - 2026-09-17

### Changed

- The print sheet of an event carries the event name and the date of the event, and it leaves the feedback address off the paper. Guests scan the code, so there is nothing left to type.
- The sheet fills one A4 page: rating stars and the question in the middle, the event below a rule, and the name of the organization at the top. The accent color comes from the organization settings.
- Version bumped to `0.24.0`.

## [0.23.0] - 2026-09-17

### Changed

- The start page of the short feedback domain leads to the product website. A link with parameters, for example campaign tracking, keeps its target, and QR code links stay untouched.
- Version bumped to `0.23.0`.

## [0.22.0] - 2026-09-17

### Changed

- The platform role unlocks plans and edits the plan matrix. `BILLING_ADMIN_EMAILS` keeps working as a fallback.
- Version bumped to `0.22.0`.

## [0.21.0] - 2026-09-17

### Added

- A preview link opens the guest page of an event at any time, also while no feedback round runs. The admin area hands it out per event; it carries a signature, lasts two hours, marks the page with a banner, stores nothing, and counts as no scan.
- Events can be archived and brought back from the admin area. An archived event falls out of the QR code and the guest page and keeps its data.
- Events can be deleted from the admin area. The confirmation names how many responses go with the event.

### Changed

- Version bumped to `0.21.0`.

## [0.20.0] - 2026-09-17

### Added

- An installation can carry several tenants. The account of the first setup runs the platform and finds them under Mandanten: every organization with plan, events, feedback count, users, and Pretix connections.
- New tenants are created there with a name and an optional slug; the slug goes into the QR code of that tenant.
- A platform admin enters a tenant and works inside it. A banner names the tenant and leads back, and both steps are written to the audit log of that tenant.
- Migration `014` gives the platform role to the account that set the installation up.

### Changed

- The sidebar marks a visited tenant, and the account endpoint reports the tenant of the session, the home organization, and the platform role.
- Version bumped to `0.20.0`.

## [0.19.2] - 2026-09-17

### Fixed

- The print page of an event QR code (`GET /admin/events/:id/qr-print`) puts the event name and the feedback address on the page as text. An event name that contains HTML, for example one imported from a ticket shop, is shown the way it was typed and stays out of the page structure.
- Printing works again. The page carries a visible button "Drucken" and receives its print script through a Content Security Policy that belongs to this single response, so the security headers of the whole API stay as strict as before.

### Changed

- The error pages and the print page share one escaping helper (`backend/src/utils/html.js`); the copy inside the error middleware is gone.
- Version bumped to `0.19.2`.

## [0.19.1] - 2026-09-17

### Fixed

- The API starts again. The shared HTML escaping helper `backend/src/utils/html.js`, which the admin routes import for the QR print sheet, was missing from the previous release, so the backend container stopped with `ERR_MODULE_NOT_FOUND`.

## [0.19.0] - 2026-09-17

### Added

- Event pictures can be maintained after an event was created: `PATCH /admin/events/:id` now accepts `imageUrl` and `imageAlt`, and every event card in the admin area carries a form for the picture URL and its description. A picture set this way is stored with the source `manual`, so the next Pretix sync leaves it alone as long as the connection does not prefer Pretix pictures. An empty picture URL clears the picture, its description, and the source again, which lets Pretix fill the picture in on the following sync.

### Changed

- Version bumped to `0.19.0`.

## [0.18.5] - 2026-09-17

### Changed

- Every event list in the admin area shows the event date next to the name, so events of a series stay apart: analytics, report by email, QR analytics, print templates, event assignments, form templates, and the lists in the Security Center.
- Version bumped to `0.18.5`.

## [0.18.4] - 2026-09-17

### Added

- The admin area names its tenant: the sidebar shows the organization with its slug, and Branding opens with name, slug, and the guest link of that tenant.

### Changed

- Version bumped to `0.18.4`.

## [0.18.3] - 2026-09-17

### Changed

- The event picture on the guest page shows in full; date and location moved below it.
- Version bumped to `0.18.3`.

## [0.18.2] - 2026-09-17

### Fixed

- Pictures of Pretix events are found again: the sync reads the shop header (`logo_image`) and the social preview (`og_image`) from the event settings and prefers the shop header.

### Changed

- Version bumped to `0.18.2`.

## [0.18.1] - 2026-09-17

### Fixed

- A Pretix sync that met an event without a picture stopped with "Cannot read properties of null". Events without a picture are imported now, and the sync continues with the following events.
- An event whose picture could not be read keeps the reason in its "image error" field, and a later successful lookup clears it.

### Changed

- Version bumped to `0.18.1`.

## [0.18.0] - 2026-09-17

### Added

- The guest page asks one question per step. Stars, single choice, yes/no, and the recommendation score move on by themselves; tags and free text have a "Weiter" button, optional questions a "Überspringen" button.
- A summary in the shape of a ticket ends the flow: every answer is listed, one tap opens it again, and sending stamps the ticket.
- New design for guests: the event picture as a backdrop, the organizer color for stars, buttons, and tags, and colors that stay readable on the dark stage.
- Stars for rating questions, a 0 to 10 scale for recommendation questions, and large buttons for yes/no and single choice. The first recommendation answer also fills the NPS value of the response.
- Tag questions offer one extra sentence, which is stored as the positive or improvement comment.
- Answers survive a reload in the same tab. Phone numbers and email addresses stay out of that storage, and the back gesture of the phone leads to the previous question.
- 13 German form templates: Schnellfeedback, Party & Club, Festival, Konzert, Geburtstagsfeier, Hochzeit, Firmen- & Weihnachtsfeier, Stadt- & Vereinsfest, Konferenz & Messe, Workshop & Seminar, Theater, Lesung & Comedy, Emotionaler Rückblick, and Nachfassen bei Kritik.
- 35 new texts for the guest flow, editable under Texts in German and English.

### Changed

- The form builder speaks German, shows an icon and the first questions per template, and previews the guest flow that results from the questions.
- Texts in the admin area are grouped with readable labels, and each text names its placeholders.
- Tag questions of the form now provide the options of the guest page; the built-in list is gone.
- The demo form starts with the two tag questions, so the first answers are taps.
- Version bumped to `0.18.0`.

## [0.17.1] - 2026-09-17

### Fixed

- German texts use proper umlauts and ß throughout: admin area, guest page, emails, notifications, and the imprint and privacy placeholders.
- PDF reports print umlauts, ß, the euro sign, and typographic quotes. Characters outside the PDF font fall back to their base letter.
- ntfy notifications with umlauts or emoji in the title arrive intact; the title header is sent as RFC 2047 encoded words.

### Changed

- Migration `013` replaces the imprint and privacy placeholders of earlier releases with the current wording, as long as nobody edited them. Edited legal texts stay unchanged.
- Version bumped to `0.17.1`.

## [0.17.0] - 2026-09-17

### Added

- Readable error messages throughout: every error says what happened and what to do next. Unexpected server failures show a reference that also appears in the backend log.
- Links opened directly in the browser (exports, QR codes, reports) show an error page.
- The guest page tells unknown QR codes, feedback rounds that start later (with their start date) and finished rounds apart, and offers a reload button when it cannot load. The new texts `not_found_*` and `not_started_*` are editable under Texts.
- Frontend tests for the API client; CI runs them before the build.

### Changed

- Admin area: every save action reports failures in a red notice and success in a blue one. Login, invitation, and password reset check empty fields before sending.
- Pretix, webhooks, chat channels, and mail servers report failures in German with the cause and a hint, also in the stored "last error" fields.
- An email notification channel reports an error while SMTP is switched off. A report by email is refused right away in that case, and a queued report fails visibly.
- Invitations say whether the email went out and show the link to share otherwise.
- Validation errors on the guest page name the affected field, rate limit messages name the waiting time.
- nginx answers `/api/*` with HTTP 503 and a JSON message while the backend is unavailable.
- The admin bundle no longer carries an unused copy of the guest page; broken special characters in the admin area are fixed.
- Version bumped to `0.17.0`.

## [0.16.0] - 2026-09-17

### Added

- New design for the public website, built around woven festival wristbands: a scannable QR code in the header area that opens the guest page, a sticky navigation that marks the current section, a mobile menu, scroll-in effects, and a copy button for the contact address. Devices that ask for reduced motion get a still page.
- The website pages switch in place without reloading. The FAQ page opens one answer at a time.
- Website admin area: headings for every section, a note next to the prices, and a closing text. An empty heading shows the default text.
- Favicon, page description, and link preview texts.

### Changed

- New default texts for the website and the plans. Migration `012` applies them where nobody saved the website or the plans in the admin area; imprint, privacy text, and contact address keep their stored values.
- Plan prices read "29 € / Monat" and each plan has its own request button text.
- The website bundles its fonts (Paytone One, Hanken Grotesk) and requests its texts while the scripts load.
- nginx compresses text responses and caches the hashed build files for a year.
- The website shows an event photo in the header area only when one is set; the placeholder image of earlier releases was removed, together with the share button on the plan cards.
- Version bumped to `0.16.0`.

## [0.15.0] - 2026-09-17

### Added

- `TRUST_PROXY` sets the number of proxy hops in front of the API. Behind a reverse proxy or tunnel, `2` keeps guests apart in rate limits and address hashes.
- `FRONTEND_PORT` and `BACKEND_PORT` set the host bindings, `POSTGRES_DATA` a bind mount for the database files.

### Changed

- Default domains: admin, invitation, and password reset links use `https://app.qrating.de`, the product website is `https://qrating.de`, QR codes stay on `https://qrat.ing`.
- The seeded contact address on the public website is `kontakt@qrating.de`. Migration `011` updates it where the old seed value is still present.
- `docker-compose.yml` passes rate limit, worker, image cache, and proxy settings from `.env` to the backend, and all services restart automatically.
- `.env.example` starts with `NODE_ENV=production` and a bind mount for the database files.
- Version bumped to `0.15.0`.

## [0.14.1] - 2026-09-17

### Fixed

- The guest feedback page loads again with PostgreSQL; every request returned HTTP 500.
- Manual events can be created again, including several events with the same name.
- The backend starts again after the first-admin setup renamed the organization. Demo data is seeded only into an empty database.
- Backend restarts keep a single demo form.
- The admin form shows errors during event creation.

### Changed

- Migration `010` replaces the Pretix identity rule on `events` with a partial unique index and removes demo forms that earlier releases duplicated. The first copy and every copy with answers stay.
- Database tests run the migrations and the main admin and guest flows in an in-process PostgreSQL (PGlite).
- CI runs the dependency audit as a separate job and an end-to-end smoke test against PostgreSQL 16.
- Version bumped to `0.14.1`.

## [0.14.0] - 2026-05-18

### Added

- Security Center with production checks for secrets, HTTPS URLs, CORS configuration, failed jobs, SMTP, legacy plaintext rows, and owner/admin 2FA coverage.
- TOTP-based two-factor authentication for admin accounts with QR setup, recovery codes, 2FA login challenge, and disable flow.
- PII Vault for explicit, audited access to low-rating callback data and newsletter emails.
- Audit log entries for first admin setup, 2FA changes, PII reveals, newsletter exports, PII deletion, and legacy plaintext cleanup.
- DSGVO-oriented deletion actions for newsletter opt-ins and low-rating contact data.
- Unit tests for the TOTP/base32 implementation.

### Changed

- Low-rating workflow no longer shows callback phone numbers or contact notes by default; authorized users must explicitly reveal them from the PII Vault.
- Admin navigation now includes a dedicated Security Center page.
- Version bumped to `0.14.0`.

## [0.13.0] - 2026-05-13

### Added

- Privacy hardening migration for encrypted newsletter email storage, encrypted low-rating contact notes, and encrypted webhook secrets for newly written data.
- Security helper tests for public payload sanitization, normalized email hashes, and encrypted webhook signatures.
- Configurable `CORS_ALLOWED_ORIGINS` for deployments with separated admin, feedback, and API domains.

### Changed

- README now highlights the legacy plaintext-data risk for upgrades from versions before `0.13.0`.
- Admin authentication now uses an HTTP-only cookie session only; JWTs are no longer returned to or stored by the frontend.
- Admin auth, invite acceptance, and password reset endpoints now have focused rate limits.
- Public event status and no-event responses now return only visitor-safe event and organization fields.
- Newsletter opt-in webhooks no longer include raw email addresses; they include only `emailProvided`, normalized email hash, and domain.
- Low-rating notifications and generic notification webhooks no longer include raw callback phone numbers or contact notes. They now point authorized users to the protected Low-Rating dashboard.
- Newsletter CSV export is restricted to Event Manager level and above, and decrypts current encrypted opt-ins only at export time.
- Webhook administration is restricted to Admin level and above, and new webhook secrets are stored encrypted.
- Admin API responses are marked `no-store`, production cookies are `Secure`, and CORS no longer reflects arbitrary origins.

### Security

- Existing plaintext newsletter emails and legacy plaintext webhook secrets may still exist in old databases. New writes use encrypted columns; rotate webhook secrets and export/reimport or clean old newsletter rows during a controlled maintenance window if the old data must be removed completely. Legacy plaintext low-rating contact notes are cleared by the migration because they may contain personal data.

## [0.12.0] - 2026-05-13

### Added

- Built-in question profiles for quick feedback, emotional event recaps, club/party events, concerts/festivals, conferences, and low-rating recovery.
- Admin API for listing question profiles, creating a form from a built-in or saved profile, and saving an existing form as a new reusable profile.
- Friendlier form builder UI with profile cards, prompt ideas, visual question type cards, guest preview, question duplication, and one-option-per-line editing.
- Unit tests for question profile normalization.

### Changed

- New blank forms without an assigned event are now saved as reusable profiles by default.
- Form creation and question mutation now verify organization/event access more consistently.

## [0.11.0] - 2026-05-12

### Changed

- Kept the product name and all current spellings as `qrating`.
- Replaced project-specific demo names and slugs with neutral demo values.
- Switched plan activation to internal operator control only.
- Rewrote README and changelog in English and added a concise production-readiness note.

### Removed

- Removed external provider flows, self-service activation, and provider webhook routes.
- Removed old project-specific demo references from code, defaults, documentation, quickstart, and migrations.

## [0.10.0] - 2026-05-07

### Added

- Configurable `billing_plans` table for Free, Pro, and Business plans.
- Admin editor for plan names, price labels, CTAs, features, visibility, highlights, and sort order.
- Admin editor for technical limits, including active events, forms, templates, users, Pretix, reports, webhooks, teams, and custom domain.
- Admin API for platform-level plan editing.
- Unit tests for dynamic plan loading and public pricing output.

### Changed

- Backend plan gates now read limits from the database instead of hard-coded constants.
- Public pricing cards and admin plan cards use the same plan configuration.
- Website content points admins to the plan editor so there is one source of truth for the product matrix.

## [0.9.0] - 2026-05-04

### Added

- SaaS-ready plan foundation with Free, Pro, and Business tiers.
- Admin page for plan status and manual plan overrides.
- Free Pro/Business overrides for platform admins configured through `BILLING_ADMIN_EMAILS`.
- Plan gates for Free event limits, Free form/template limits, and Business team management.

### Changed

- Product matrix now separates Free, Pro, and Business more clearly.
- Free contains only basic features and a small set of form templates.
- Pro contains product features except custom domain and team management.
- Business contains custom domain, teams, and management features.

## [0.8.0] - 2026-05-04

### Added

- SaaS-ready marketing website on `/` with hero, features, workflow, offer cards, FAQ preview, and CTAs.
- Editable website content in the admin area.
- Public FAQ, imprint, and privacy pages.
- `site_content` table for landing page, FAQ, imprint, and privacy content.
- Public API for site content and admin API for editing site content.
- Local marketing hero image so the landing page works without external media services.
- Unit test for website content normalization.

## [0.7.0] - 2026-05-04

### Added

- Separate admin and feedback domains.
- `ADMIN_APP_URL` and `FEEDBACK_APP_URL` environment values.

### Changed

- QR codes, print templates, and event feedback links default to `https://qrat.ing`.
- Admin invitations and password reset links default to `https://qrating.app`.
- Docker Compose, quickstart, `.env.example`, and README were updated for split domains.

## [0.6.0] - 2026-05-04

### Changed

- Product naming moved fully to qrating.
- Package names, Docker tags, quickstart variables, default database name, cookie/storage keys, export filenames, mail text, webhook headers, and PDF report titles use qrating naming.
- Quickstart and documentation use `/opt/qrating`, `QRATING_*` variables, and `brightcolor/qrating`.
- Browser-facing API calls use same-origin `/api` URLs in production.

## [0.5.0] - 2026-05-03

### Added

- First-admin setup flow.
- Password reset request and confirmation endpoints.
- Frontend setup, forgotten-password, and reset-password screens.
- Documentation for reverse proxy and first-login behavior.

### Changed

- Removed the seeded default admin account.
- Login fields are no longer prefilled.

## [0.4.1] - 2026-05-03

### Added

- Public GitHub repository at `https://github.com/brightcolor/qrating`.
- Docker CI workflow.
- One-command installation into `/opt/qrating` with generated secrets, `.env` initialization, and `docker compose up -d --build`.
- Quickstart documentation for public and private repositories.

### Changed

- CI uses the current Node runtime and validates backend tests, frontend builds, and Docker smoke checks.

## [0.4.0] - 2026-05-03

### Added

- User management with roles, event assignments, invitations, password reset support, and user status.
- Data retention configuration and anonymization jobs.
- Newsletter opt-in webhook event.
- More production-oriented Pretix sync scheduling.
- Expanded image cache metadata.
- QR source analytics.
- Monitoring page for jobs, Pretix, SMTP, and webhooks.
- Improved wallboard and product UX polish.

## [0.3.0] - 2026-05-02

### Added

- Role and permission model for Owner, Admin, Event Manager, Analyst, and Support.
- Background job table and worker.
- Low-rating workflow with encrypted callback phone number, status, assigned user, and internal note.
- Report delivery by email through the background worker.
- Code splitting between admin and public bundles.
- German and English public text foundation.
- Public anti-spam settings.
- Branding settings.
- Production-oriented migration structure.

## [0.2.0] - 2026-05-01

### Added

- Expanded PDF event reporting.
- Configurable SMTP settings in the admin area.
- Low-rating notification channels and per-user channel selection.
- Friendly low-rating callback request in the guest form.
- README modernization and SemVer structure.

## [0.1.0] - 2026-04-30

### Added

- Initial self-hosting MVP.
- PostgreSQL data model and migrations.
- Admin login and event management.
- Manual events and Pretix event sync.
- Pretix settings sync with image detection.
- EventResolver and PretixImageResolver services with unit tests.
- Dynamic organization QR code and event-specific QR code.
- Public mobile feedback page with event image, rating, free text, newsletter opt-in, and thank-you page.
- Form builder foundation.
- Analytics dashboard, CSV export, XLSX export, and PDF report foundation.
- Docker Compose, `.env.example`, seed data, and installation documentation.
