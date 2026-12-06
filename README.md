# Hotel Reservation and Management System

A secure, multilingual web application that helps a hotel's receptionists and
managers handle rooms, guests, reservations, check-in and check-out, extra
services, billing with taxes, and management reports, without double bookings.

Semester project for the *Python Programming* course (Engineering, Cybersecurity,
1st year). Built in two-week sprints; see the [roadmap](docs/roadmap.md).

[![CI](https://github.com/MrWillingten/hotel-management-system/actions/workflows/ci.yml/badge.svg)](https://github.com/MrWillingten/hotel-management-system/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-a0522d)
![Languages](https://img.shields.io/badge/UI-English%20%7C%20Fran%C3%A7ais%20%7C%20%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-a0522d)

| Sign-in (light) | Front-desk dashboard (dark) | Arabic, right-to-left |
|---|---|---|
| ![Sign-in page with the animated signature](docs/screenshots/sign-in-light.jpg) | ![Dashboard with the Needs attention panel](docs/screenshots/dashboard-dark.jpg) | ![Dashboard in Arabic](docs/screenshots/dashboard-arabic-rtl.jpg) |

| Availability grid (demo data) | The same grid in Arabic | Guest search |
|---|---|---|
| ![Availability grid: reserved nights dotted, occupied solid](docs/screenshots/availability-grid.jpg) | ![Availability grid in Arabic](docs/screenshots/availability-arabic-rtl.jpg) | ![Guest list with masked document numbers](docs/screenshots/guests-dark.jpg) |

| Bill with taxes and a deposit | Issued invoice (A4, print-ready) | Management reports (demo data) |
|---|---|---|
| ![Bill preview with VAT and the payment form](docs/screenshots/bill-dark.jpg) | ![Invoice printed on an A4 sheet](docs/screenshots/invoice.jpg) | ![Reports with period presets, occupancy and revenue](docs/screenshots/reports-dark.jpg) |

## Status

**Code complete and in daily use with demo data** (Sprints 1–7; the version
number stays 0.9.0 until the v1.0.0 release). The application can:

* **Run the front desk**: a "Needs attention" panel first (late arrivals, rooms not ready, overdue departures, unpaid invoices), then today's arrivals (room ready or not, VIP, returning guest, deposit paid), departures and guests in the house with what each still owes, check-in, no-shows, check-out and rooms to clean
* **Find anything from one search box**: a reservation code, an invoice number, a room number or a guest's name, on every page
* **Take reservations** for one or more rooms, quoting the whole stay before the guest is chosen, with exact prices locked per night, and explain refusals with free alternatives
* **Change, move and cancel reservations**, applying the hotel's late-cancellation fee (20 % by default) automatically
* **Bill exactly**: nights at their locked prices, extra services, manager discounts (capped), taxes by guest (everyone, foreigners or nationals) with per-stay exemptions, deposits, payments and refunds, all in integer millimes
* **Issue invoices** at check-out with gap-free numbers (`F-2026-00001`) on a branded A4 sheet; issued invoices can never be changed
* **Show availability** as a rooms × 14 nights grid, readable without colour and filterable by category
* **Never double-book**, even when two receptionists click at the same moment (proved by a race test)
* **Report to management**: occupancy, revenue, average rates, cancellations and balances for any period (one-click presets), with SVG charts and safe CSV exports
* **Close each day** with a night audit that shows a preview first, and price rooms by **season and weekend**
* **Manage rooms, guests and staff** with checked guest details (passport, phone, e-mail), duplicate detection, masked ID numbers, role-based access, and delete-or-archive for records with a history
* **Protect accounts** with two-factor sign-in (required for managers), a tamper-evident audit log and daily backups
* **Speak English, French and Arabic** (right-to-left), in light or dark mode, on any screen size, with a Help page and a walk-through for new accounts
* **Run anywhere**: a Windows executable, a Docker image, and a read-only JSON API for other programs
* 750+ automated tests (97 % coverage), run on Ubuntu and Windows by GitHub Actions

Still to come: the final report and the live demonstration (14 December), then
the v1.0.0 release ([roadmap](docs/roadmap.md), [checkpoints](docs/checkpoints.md)).

## Quick start

Requires **Python 3.11 or newer**. Works on Windows 10/11 and Linux.

**Linux**

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

**Windows (PowerShell)**

```powershell
py -m venv .venv
```

```powershell
.venv\Scripts\Activate.ps1
```

**Then, on both systems** (the lock file pins every dependency by hash). Type
`python -m pip`, not plain `pip`: the lock also pins pip itself, and on Windows the
`pip` command cannot replace its own `pip.exe`, so it would stop before installing anything.

```bash
python -m pip install --require-hashes -r requirements-dev.lock
```

```bash
python -m pip install --no-deps -e .
```

```bash
python -m hotel create-manager
```

```bash
python -m hotel run
```

Open <http://127.0.0.1:8000> and sign in with the account you just created.

| Command | What it does |
|---|---|
| `python -m hotel run` | Production server (Waitress) on 127.0.0.1:8000 |
| `python -m hotel run --dev` | Development server with auto-reload and debugger |
| `python -m hotel init-db` | Create or upgrade the database |
| `python -m hotel create-manager` | Create the first manager account |
| `python -m hotel reset-password USERNAME` | Give an account a temporary password (for example a forgotten manager password) |
| `python -m hotel reset-totp USERNAME` | Forget an account's two-factor phone (lost phone and recovery codes) |
| `python -m hotel night-audit [--date DAY]` | Close a finished day: no-shows, overdue departures, frozen figures (also automatic at start-up) |
| `python -m hotel seed --demo` | Fill an empty hotel with fictional demo data and demo accounts |
| `python -m hotel backup` | Write a backup now (also done automatically every day) |
| `python -m hotel restore FILE` | Replace the database with a backup (stop the application first) |
| `python -m hotel audit verify` | Check that no audit-log entry was altered or removed |
| `python -m hotel version` | Show the version |

Data (database, secret key, logs) is stored in `./instance`, or in the folder
named by `HOTEL_DATA_DIR`. See [docs/deployment.md](docs/deployment.md) for all
settings and for using the application from several computers over HTTPS.

**With Docker:** `docker build -t hotel .` then
`docker run -d -p 127.0.0.1:8000:8000 -v hotel-data:/data hotel`; for several
workstations behind HTTPS, `docker compose up -d` in `deploy/` (see
[docs/deployment.md](docs/deployment.md#with-docker)).

**Windows without Python:** download `hotel.exe` (artifact *hotel-windows*
of a CI run, or a release) and double-click it; see
[docs/deployment.md](docs/deployment.md#windows-program-no-python-needed).

**JSON API:** other programs can read rooms, availability, reservations and
report figures with a manager's token; see [docs/api.md](docs/api.md).

## Tests and quality checks

```bash
pytest --cov
```

```bash
ruff check . && ruff format --check .
```

```bash
bandit -c pyproject.toml -r src
```

```bash
pip-audit --skip-editable
```

* `tests/unit` – domain rules, no database (includes property-based tests with Hypothesis)
* `tests/integration` – services against a real SQLite file (transactions, lockout, sessions)
* `tests/e2e` – full HTTP requests (access control on every route, CSRF, headers, XSS, translations)

## Architecture

```
web/ (Flask)  ─┐
cli.py        ─┴→ services/ → domain/ ← persistence/ (SQLite)
```

The domain is pure Python and never imports Flask or SQLite; a test enforces it.
Read more in [docs/architecture.md](docs/architecture.md).

| Document | Contents |
|---|---|
| [project-structure.md](docs/project-structure.md) | **Every folder and file and what it does** |
| [checkpoints.md](docs/checkpoints.md) | The professor's checkpoints CP1–CP4 and where each is answered; task allocation |
| [requirements.md](docs/requirements.md) | Actors, business rules, decisions on ambiguous points, scenarios |
| [architecture.md](docs/architecture.md) | Layers, modules, request lifecycle, error handling |
| [data-model.md](docs/data-model.md) | ERD and relational schema |
| [user-guide.md](docs/user-guide.md) | Every page and button, per role, with examples |
| [diagrams/](docs/diagrams/README.md) | UML use case and class diagrams (draw.io files, open at app.diagrams.net) |
| [security.md](docs/security.md) | Threat review and the status of each control |
| [asvs.md](docs/asvs.md) | OWASP ASVS 5.0 Level 1 self-assessment |
| [test-evidence.md](docs/test-evidence.md) | Which test proves each scenario and business rule |
| [manual-checks.md](docs/manual-checks.md) | Browser and real-Windows checklists |
| [api.md](docs/api.md) | The read-only JSON API |
| [roadmap.md](docs/roadmap.md) | Sprints, Git workflow, Definition of Done |
| [adr/](docs/adr) | Architecture decision records |
| [translations.md](docs/translations.md) | How to update the French and Arabic texts |
| [research/hotel-ux-research.md](docs/research/hotel-ux-research.md) | How hotel software is designed; the research behind the Sprint 7 front-desk improvements |
| [prototype/](prototype/README.md) | Checkpoint 2: the core rules as plain functions and collections, with the brief's scenarios |
| [report/](report/) | Checkpoint documents: [CP1 – Analysis](report/cp1/CP1-Analysis.pdf), [CP2 – Procedural prototype](report/cp2/CP2-Procedural-Prototype.pdf) |

## Development notes

This project is developed with the assistance of Claude Code (Anthropic).
Commits written with the assistant carry a `Co-Authored-By` trailer.

## Credits

* Fonts: [Inter](https://rsms.me/inter/), [Playfair Display](https://github.com/clauseggers/Playfair)
  and [Noto Sans Arabic](https://notofonts.github.io/), SIL Open Font License 1.1
  (licence texts in `src/hotel/web/static/fonts/`)
* [Great Vibes](https://fonts.google.com/specimen/Great+Vibes) font (SIL Open Font License)
* Phone-number rules: Google's [libphonenumber](https://github.com/google/libphonenumber) via `phonenumberslite` (Apache 2.0)
* Common-password list derived from [SecLists](https://github.com/danielmiessler/SecLists) (MIT)

## License

[MIT](LICENSE) © 2026 MrWillingten
