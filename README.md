# Laravel Sail + Docker

A **Laravel 11** application set up to run with **Laravel Sail** — Laravel's official Docker development environment. The project is a clean Laravel skeleton (welcome page, `User` model, default migrations) used to practice and verify the Sail/Docker workflow.

## What's included

- Laravel 11 skeleton application (PHP 8.2+, Vite frontend build).
- `docker-compose.yml` defining the Sail services (application container and database).
- Default migrations: users, cache, and jobs tables.
- PHPUnit test setup.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2+, Laravel 11 |
| Dev environment | Laravel Sail (Docker) |
| Frontend | Blade, Vite |
| Database | MySQL (via Sail service) |

## Getting started

### Requirements

- Docker Desktop (or Docker Engine + Compose)
- Composer (for the initial install)

### Installation

```bash
git clone https://github.com/mohamedelfert/laravel-sail.git
cd laravel-sail

composer install
cp .env.example .env
php artisan key:generate
```

### Run with Sail

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan migrate
```

The application will be available at `http://localhost` (or the `APP_PORT` configured in `.env`).

Useful Sail commands:

```bash
./vendor/bin/sail artisan test   # run tests
./vendor/bin/sail npm run dev    # build frontend assets
./vendor/bin/sail down           # stop the containers
```

### Run without Docker

```bash
php artisan migrate
npm install
npm run dev
php artisan serve
```
