# CLAUDE.md – working notes for this project

Read this first in every session (and again after a context compaction).
Two parts: **stable rules** (never delete) and **living status** (trim as
work finishes: move details to `CHANGELOG.md` / `docs/roadmap.md`, keep a
one-line pointer here).

---

## Part 1 – Stable rules

### The project
- Semester project, *Python Programming*, Engineering Cybersecurity 1st year.
  Brief: **Project 3 – Hotel Reservation and Management System** (PDF outside
  the repo: `../Python_Semester_Project_Student_Reference.docx.pdf`).
- Solo student (GitHub **MrWillingten**). Repo:
  https://github.com/MrWillingten/hotel-management-system (public).
- Web app (Flask) instead of the minimum terminal app. Professor's rule:
  *anything not studied in class is allowed, but she will ask about it;
  explaining it right is a bonus, failing is a minus.* → keep the stack
  small and every line explainable; disclose AI assistance (README does).
- Scope decision: **everything** – must-haves, nice-to-haves and stretch
  goals, plus English/French/Arabic (RTL). Cut order exists in
  `docs/roadmap.md` but is only used if the calendar forces it.
- **Professor's Student Guide (received 19 Oct, `~/Downloads/Python_Semester_Project_Student_Gui.pdf`):**
  CP1 analysis 19/10, CP2 procedural prototype 02/11, CP3 OOP 16/11, CP4 integration
  30/11, **final demo 14/12/2026**; deliverables include a **printed report of 10 to at most 15 pages + PDF** (professor, 19 Oct)
  (supersedes the 40–50 pages below). Map: `docs/checkpoints.md`.
- Calendar: **final demo 14/12/2026**; the report (10–15 pages, printed + PDF) is handed in
  with it. Recommended (not yet agreed with the student): freeze features now; only fixes,
  the report, demo preparation and v1.0.0 until the demo.

### Where the truth lives
| Topic | File |
|---|---|
| Business rules BR1–26, decisions Q1–Q5/A–H (taxes in scope) | `docs/requirements.md` |
| Layers, modules, error handling | `docs/architecture.md`, `docs/adr/` |
| ERD + schema (✅ = exists) | `docs/data-model.md` |
| Threat review and control status | `docs/security.md` |
| Sprints, stories, DoD, Git workflow, retrospectives | `docs/roadmap.md` |
| What each release contains | `CHANGELOG.md` |
| UML (2 use case, 3 class diagrams) | `docs/diagrams/*.drawio` (student's choice: editable at app.diagrams.net, export PDF for the report; update classes by hand after domain changes) |
| Every page/button per role; Help page content | `docs/user-guide.md`, `web/help.py` |
| Every folder/file explained; professor's checkpoints + task allocation | `docs/project-structure.md`, `docs/checkpoints.md` (update both when files/checkpoints change) |

### Architecture in one breath
`web/ (Flask) → services/ → domain/ ← persistence/ (SQLite)`; `cli.py` uses the
same services. Domain is pure Python (test enforces imports). Composition
root: `bootstrap.build_services()`. Every write = one `UnitOfWork`
(`BEGIN IMMEDIATE`). Errors carry codes → translated in `web/messages.py`.
Money = integer millimes (`Money`), stays = half-open `StayPeriod`, time from
an injected `Clock` (Africa/Tunis). `room_night` PK(room_id, night) makes
double booking impossible in the DB (ADR 0004). Audit log is hash-chained.

### Commands (venv: `.venv`, Python 3.14 locally; CI 3.11 + 3.13 + 3.15, Ubuntu + Windows)
```
.venv/bin/python -m pytest -q --cov                 # 90 % floor
.venv/bin/ruff check . && .venv/bin/ruff format --check .
.venv/bin/bandit -c pyproject.toml -r src -q
.venv/bin/python scripts/i18n_sync.py [new.json]    # after changing UI text
HOTEL_DATA_DIR=/tmp/x .venv/bin/python -m hotel seed --demo   # demo data
```
Preview server: `.claude/launch.json` ("hotel", port 8765, data dir in the
session scratchpad). Re-run `uv pip install -e .` after a version bump.

### Workflow (follow exactly)
1. Milestone + one issue per story on GitHub before coding a sprint.
2. One branch per story group (`feat/<id>-name`), Conventional Commits,
   PR with `Closes #n`, wait for the 5 CI checks, **squash-merge**.
3. After a squash merge, rebase the next branch with
   `git rebase --onto origin/main <old-base-commit>`.
4. Never chain `git commit` and `git push` in one command (a blocked commit
   would still push). gitleaks blocks inline passwords in tests → use
   module constants (`TEMP = "..."`).
5. Every user-visible string translatable; run `scripts/i18n_sync.py`;
   avoid plural nouns in strings ("Nights: %(n)s", not "%(n)s nights").
6. SQL: only `?` parameters; dynamic fragments via fixed templates
   (`_TEMPLATE.format(where=...)`), whitelisted ORDER BY, `escape_like`.
7. End of sprint: docs + CHANGELOG + version bump in `pyproject.toml`,
   lock files if deps changed (`uv pip compile ... --universal
   --generate-hashes`), annotated tag `vX.Y.0`, GitHub release, close milestone.
8. Commits end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`;
   PR bodies end with the Claude Code line.
9. Definition of Done includes: *the student can explain every changed
   line* – explain key decisions in the summary to the user.
10. Never enter passwords/sudo for the user; ask them to run such commands.

### Style
Comments explain *why*, briefly, in the same density as existing code.
Templates: `macros/forms.html` (field, select, textarea, checkbox,
form_errors, csrf), logical CSS properties only, tokens in `app.css`,
icons in `macros/icons.html`. Tests: unit (domain), integration (services +
SQLite), e2e (Flask client). Shared fixtures `hotel`, `signed_in` in
`tests/conftest.py`.

---

## Part 2 – Living status (trim as it changes)

### Done
- Phases 1–5 (analysis, architecture, growth, security review, agile plan).
- Sprints 1–5 → v0.1.0 … v0.9.0 (code complete). Details: `CHANGELOG.md`, `docs/roadmap.md`.
- Sprint 5 map: reports `domain/reports.py` + `repositories/reports.py` + `services/reports.py`;
  charts `web/charts.py` + `macros/charts.html`; CSV `web/csv_export.py`; night audit
  `domain|services/night_audit.py` (catch-up in `cli.cmd_run`); prices `domain/pricing.py`;
  anonymisation `Guest.anonymise` + `GuestService.anonymise`; demo replay `demo.py`
  (`history_days`). Migrations 0012–0014.
- Accounts: passwords are only stored as scrypt hashes (unrecoverable). First
  manager: `hotel create-manager`; staff: Staff page (temporary password);
  forgotten password (even the last manager): `hotel reset-password USERNAME`.
- Sprint 4 map (to find things fast): front desk `services/front_desk.py`;
  check-in/no-show in `services/reservations.py`; extras `domain|services/extras.py`
  (named "extras" to avoid clashing with the service layer); settings
  `domain/settings.py` + `services/hotel_settings.load_settings(uow)`; taxes
  `domain/taxes.py`; bill `domain/billing.build_bill()` + `services/billing.bill_for(uow, r)`;
  invoices `domain|services/invoices.py` (`issue_invoice` also used by cancel/no-show).
  Migrations 0007–0010. Web: blueprints `billing`, `extras`, `hotel_settings`, `invoices`.

### Done since v0.9.0 (details: roadmap Sprint 6/7, CHANGELOG [Unreleased]) – map to find things
- **Sprint 6** (milestone #5): 6.1 TOTP `domain/totp.py`, `services/two_factor.py`, two-step login
  in `services/auth.py`, gate in `web/security.py` (ADR 0006; conftest `enrol_two_factor`,
  `login_with_code`: advance the clock 30 s after enrolling; tests jumping > 7 days with a manager
  must enrol). 6.2 Docker `Dockerfile`, `deploy/` (no Docker locally: CI is the test). 6.3 JSON
  API `blueprints/api.py`, `@api_token_required`, `docs/api.md`. 6.4 Windows exe `packaging/windows/`.
  6.5 room move `Reservation.move_room` + `reservation_room.moved_out_on` (use `current_rooms` for
  *now*). 6.6 `docs/asvs.md`, `test-evidence.md`, `manual-checks.md` (#72 open until the student
  does the Firefox/Edge/real-Windows column). 6.10–6.14 user guide + Help (`web/help.py`),
  scrollbar, sign-in signature (`partials/auth_hero.html`), A4 invoice (`.invoice-doc`), walk-
  through (`web/tour.py`, `onboarding`). 6.15 guest checks (`domain/guests.py`, `phonenumberslite`,
  `web/countries.py`), 6.16 tax payers + exemptions (`taxes_for_stay`), 6.17 delete-or-archive
  (`domain/removal.py`, `archived_at`). Migrations up to 0020.
- **UML**: `docs/diagrams/*.drawio` (2 use case, 3 class; editable at app.diagrams.net).
- **Checkpoints**: CP1 and CP2 PDFs in `report/cp1|cp2/` (HTML + WeasyPrint, `build.sh
  "Ahmed Amine Zouaoui" <python with weasyprint>`; covers without the repo link on purpose).
  CP2 = `prototype/` (functions + dict/list/tuple/set only, mirrors CP1; written *after* the app:
  say so honestly if asked). Map: `docs/checkpoints.md`.
- **Sprint 7 "Front-desk UX"** (milestone #6 closed; from `docs/research/hotel-ux-research.md`,
  after the Web Dev professor's review): in-house list + balances and arrival cards
  (`services/front_desk.py`: `balances`, `ArrivalCard`), `macros/billing.balance_badge`, safer
  buttons, dotted reserved cells + category filter, `ReservationService.stay_prices`, search box
  `blueprints/search.py`, `services/attention.py` (Needs attention), report `presets()`,
  `NightAuditService.preview`. Research "Should/Could" items are left unless time allows.
- **Repo sync (2 Dec)**: everything merged, `main` the only branch, README screenshots retaken
  (headless Firefox + Selenium on fresh demo data; script was one-off in the scratchpad), CP PDFs
  tracked (large-file hook exempts `report/cpN/CPN-*.pdf`).
- **Lessons**: GitHub closes a stacked PR when its base branch is deleted by a merge → stack only
  on `main` or retarget first. `main` requires up-to-date branches (strict): rebase before merging.
  GitHub Actions was blocked in November ("account locked due to a billing issue"): if CI stops,
  the student must check GitHub → Billing. The preview server caches templates: restart it after
  template changes. Running the app: `.venv/bin/python -m hotel run`.

### Next (in order)
1. **Report** (story 6.7, #73): **10–15 pages**, printed + PDF, English. Format not yet confirmed
   with the student (LaTeX/Overleaf was planned; the CP documents used HTML + WeasyPrint) — ask.
   The assistant drafts the technical parts; **the student writes the introduction, personal
   retrospectives, lessons learned, difficulties and the conclusion** (placeholders, never write
   them). Declare AI assistance. Reuse the UML PDFs (export from draw.io) and CP1/CP2 material.
2. **Demo** (6.8, #74) on 14 Dec: script with timings, likely questions, rehearsal checklist.
3. **v1.0.0** (6.9, #75): version bump, CHANGELOG, tag, release; close milestone #5.

### Known open issues / limitations (not bugs yet fixed)
- French and Arabic texts reviewed once (AI) → a native-speaker read before the
  demo with `scripts/i18n_review.py`.
- Shortening a stay within 48 h charges no fee; early departure charges no
  fee either (decision F, documented).
- Check-out is allowed with a balance due (shown under "Unpaid after
  departure"); there are no credit notes: corrections after an invoice are
  payments/refunds on the reservation.
- Demo tax rates (VAT 7 %, 19 % on services, 3 DT/adult/night) are examples
  to verify against Tunisian regulations.
- Phone numbers stored before 6.15 may lack +216 (shown formatted anyway; duplicate
  detection compares the stored form).
- Daily automatic backup runs at start-up only; long-running servers need a
  scheduled `hotel backup` (documented in `docs/deployment.md`).
- No JavaScript at all (CSP): printing is the browser's Ctrl+P.
- The manager's "Needs attention" panel verifies the whole audit chain on each dashboard
  load (21 ms for 2,205 entries; linear) — cache it if the log grows large.

### Bugs found and fixed (lessons)
- Regenerating `requirements-dev.lock` with a newer uv dropped `typing-extensions`
  (<3.13 marker) → when adding a dependency, regenerate `requirements.lock` but
  only insert the new block into the dev lock; check `git diff` of both.
- `.gitignore` `backups/` hid `templates/backups/` → anchor root patterns.
- Availability skipped maintenance nights (`IS NOT NULL` with no exclusion);
  DB key contained it → test both kinds of blocked night.
- Hidden grid labels widened RTL pages → `position: relative` on cells.
- Leaked SQLite handle on corrupt files → close in `connect()` on error.
- Jinja `_()` always %-formats: a literal `%` in a translatable string must be `%%`.
- A nested Unit of Work inside another waits on its own write lock → pass
  the open `uow` to helpers (`load_settings(uow)`, `bill_for(uow, r)`).
- Blueprint module named `settings` was shadowed by `create_app(settings)` → `hotel_settings`.
- Amounts/percentages render with a non-breaking space (`\u00a0`) → tests must use it;
  in templates amounts are also wrapped in `<bdi>`.
- Chained commit+push happened again (formatter hook changed a file) → PR showed
  no change; always commit, check, then push separately.
- Demo replay clock jumped past "now" when started in the afternoon → start at
  07:00 on day one and stop the evening before today.
