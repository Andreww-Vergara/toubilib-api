# Toubilib – Medical Appointment REST API

REST API to book and manage medical appointments, built with **PHP 8, Slim 4, PHP-DI and PostgreSQL** following a **hexagonal architecture** (domain / application / adapters).

Individual project – BUT Informatique, 3rd year, Web and Mobile Development track, IUT Nancy-Charlemagne (France), 2026.

![PHP](https://img.shields.io/badge/PHP-8-777BB4?logo=php&logoColor=white)
![Slim](https://img.shields.io/badge/Slim-4-74a045)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/tests-Pest-F28D1A)

## Features

- List practitioners and see their details, schedule and booked time slots
- Book an appointment, with business-rule validation
- Cancel, mark as attended ("honored") or mark as missed an appointment
- JSON responses with **HATEOAS links** (only the actions allowed for the current state are shown)
- JSON error responses with the right HTTP status codes (400, 404, 405, 409, 422)
- CORS middleware

## Tech stack

| Layer | Tools |
|---|---|
| API | PHP 8, Slim 4, PSR-7 |
| Architecture | Hexagonal (ports and adapters), dependency injection with PHP-DI, DTOs, validators |
| Database | PostgreSQL with PDO, Adminer |
| Tests | Pest (unit tests with in-memory repositories), Bruno (API test collection) |
| Environment | Docker, Docker Compose |

## Getting started

Requirement: Docker Desktop (or Docker Engine + Compose).

```bash
# 1. Configuration files (not versioned: they hold the passwords)
cp toubilib.env.dist toubilib.env
cp app/config/.env.dist app/config/.env

# 2. Start (the first start runs composer install)
docker compose up -d
```

The database is created and filled automatically on first start from `app/sql/*.sql`.

| Service | URL |
|---|---|
| API | http://localhost:7080 |
| API + database health check | http://localhost:7080/health |
| Adminer | http://localhost:8880 (PostgreSQL, server `toubilib.db`, credentials from `toubilib.env`) |

Reset the database (removes the appointments created during tests):

```bash
docker compose down && docker compose up -d
```

## Tests

Pest unit tests (domain, DTOs, services) run without a database thanks to in-memory repositories:

```bash
docker compose exec api.toubilib php vendor/bin/pest
```

API tests: **Bruno** collection in `bruno/` (Open Collection → `bruno` folder → `local` environment → *Run*).

## Endpoints

| # | Feature | Method and URI | Success | Errors |
|---|---|---|---|---|
| 1 | List practitioners | `GET /praticiens` | 200 | |
| 2 | Practitioner details | `GET /praticiens/{id}` | 200 | 404 |
| 3 | Appointment details | `GET /rdvs/{id}` | 200 | 404 |
| 4 | Practitioner schedule | `GET /praticiens/{id}/rdvs?debut=&fin=` | 200 | 404, 422 |
| 5 | Book an appointment | `POST /rdvs` | 201 + `Location` | 400, 409, 422 |
| 6 | Cancel an appointment | `PATCH /rdvs/{id}/annuler` | 200 | 404, 409 |
| 7 | Booked time slots | `GET /praticiens/{id}/creneaux?debut=&fin=` | 200 | 404, 422 |
| – | Mark attended / missed | `PATCH /rdvs/{id}/honorer` · `/ignorer` | 200 | 404, 409 |

`debut` and `fin` (start and end): `2025-12-05` (whole day) or `2025-12-05T08:00:00`.

`POST /rdvs` body:

```json
{
  "praticien_id": "4305f5e9-be5a-4ccf-8792-7e07d7017363",
  "patient_id": "da362a38-c1bf-39ed-8b2e-3bc99a86cfde",
  "date_heure_debut": "2026-12-07 10:00",
  "motif_visite": "CO"
}
```

`motif_visite` (reason for the visit): `CI` first consultation (30 min), `CO` consultation (20 min), `CS` follow-up (15 min).

### Response format

Resources and collections share the same structure, with HATEOAS links:

```json
{ "type": "ressource", "rendez_vous": { "...": "..." }, "links": { "self": { "href": "/rdvs/..." } } }
```

The `annuler`, `honorer` and `ignorer` links are only present while the appointment is still `PREVU` (scheduled).
Errors are returned as JSON: `{ "error": { "status": 409, "message": "..." } }`.

## Business rules

- The appointment must be in the future, **Monday to Friday**, fully inside **09:00–12:00** or **14:00–19:00**.
- A **first consultation** is only possible if the practitioner accepts new patients.
- The time slot must not **overlap** another appointment of the practitioner (cancelled appointments free their slot).
- An appointment only changes state while it is `PREVU`: **cancel** before it starts, **mark attended** or **missed** once it has started.

## Code organization

```
app/
├── config/
│   ├── settings.php      configuration values (read from .env)
│   ├── services.php      PDO, repositories, business services  ┐ PHP-DI container
│   ├── api.php           Slim actions and middlewares          ┘ (no autowiring)
│   ├── routes.php
│   └── bootstrap.php
├── src/
│   ├── domain/           entities, business rules and exceptions
│   ├── application/      services (use cases), DTOs, validator, ports (interfaces)
│   └── adapters/         api/ (Slim actions, middlewares) and pdo/ (PostgreSQL repositories)
└── tests/pest/           domaine/, dto/, services/, fakes/ (in-memory repositories)
```

> The domain only depends on its own interfaces: `services.php` binds each port to its adapter, so the database can be replaced by in-memory repositories in the tests.

## Author

**André Alan Vergara de Loera** – [GitHub](https://github.com/Andreww-Vergara)
