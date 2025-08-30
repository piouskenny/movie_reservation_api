# Movie Reservation System – Backend Blueprint (Laravel 11 + PostgreSQL)

> A pragmatic, production-ready plan to build the backend with clear data model, endpoints, and guardrails against overbooking.

---

## 1) High-Level Architecture

- **Backend**: Laravel 11 (PHP 8.2+), Laravel Sanctum for API auth (personal access tokens / SPA tokens).
    
- **Database**: Mysql or SQLite
    
- **Queue / Async**: Laravel Queue (Redis) for expiring held seats, sending emails, and report generation if needed.
    
- **Storage**: Local or S3-compatible for poster images (if backend manages file uploads).
    
- **Observability**: Laravel Telescope (dev), structured logs.
    

---

## 2) Core Concepts & Flows

### Roles

- **Admin**: manage movies, auditoriums, showtimes, reporting, and promote users.
    
- **User**: browse movies & showtimes, hold and confirm seats, cancel upcoming reservations.
    

### Seat lifecycle

1. **Available** → user requests a hold (temporary lock) for specific seats on a showtime.
    
2. **Held** (`status='HELD'`, `expires_at` set) → prevents others from taking those seats while user is paying/confirming.
    
3. **Confirmed** (`status='CONFIRMED'`) → seats are officially booked.
    
4. **Cancelled/Expired** → returns seats to pool (status becomes `CANCELLED` or record removed; we’ll keep history with status).
    

**Hold TTL**: e.g. 10 minutes. A scheduled job reaps expired holds.

**Overbooking prevention**: DB-level partial unique index on `(showtime_id, seat_id)` for rows where `status IN ('HELD','CONFIRMED')`.

### Showtime scheduling

- Each **showtime** belongs to an **auditorium** (theater room) which defines its seat map.
    
- Constraint: **no overlapping** showtimes in the same auditorium.
    

---

## 3) Data Model (ERD – conceptual)

- `users (id, name, email, password_hash, role)`
    
- `genres (id, name)`
    
- `movies (id, title, description, poster_url, runtime_mins, rating, release_date)`
    
- `movie_genre (movie_id, genre_id)`
    
- `auditoriums (id, name, seat_rows, seat_cols)`
    
- `seats (id, auditorium_id, label, row, col)`
    
- `showtimes (id, movie_id, auditorium_id, starts_at, price_cents)`
    
- `reservations (id, user_id, showtime_id, code, status, total_cents, created_at)`
    
- `reservation_items (id, reservation_id, seat_id, status, held_expires_at)`
    
- `payments (id, reservation_id, amount_cents, provider, provider_ref, status)` (optional extension)
    

> **Note**: We maintain per-seat status in `reservation_items` so we can hold or cancel at seat granularity (usually all seats in one reservation share the same status).

---

## 7) API Endpoints (v1)

### Auth

- `POST /api/v1/auth/register` – name, email, password → token
    
- `POST /api/v1/auth/login` – email, password → token
    
- `POST /api/v1/auth/logout` – revoke token
    
- `GET /api/v1/auth/me` – current user
    

### Movies & Genres (public)

- `GET /api/v1/genres`
    
- `GET /api/v1/movies?date=YYYY-MM-DD&genre=ID&search=string`
    
- `GET /api/v1/movies/{movieId}`
    
- `GET /api/v1/movies/{movieId}/showtimes?date=YYYY-MM-DD`
    
- `GET /api/v1/showtimes/{showtimeId}/seats` → returns seat map + availability
    

### Admin Movie Management

- `POST /api/v1/admin/movies` (title, description, poster_url, runtime_mins, rating, genres[])
    
- `PATCH /api/v1/admin/movies/{id}`
    
- `DELETE /api/v1/admin/movies/{id}`
    
- `POST /api/v1/admin/auditoriums` (name, rows, cols)
    
- `POST /api/v1/admin/auditoriums/{id}/seats/generate` (generate A1.. rows*cols)
    
- `POST /api/v1/admin/showtimes` (movie_id, auditorium_id, starts_at, price_cents)
    
- `DELETE /api/v1/admin/showtimes/{id}`
    
- `POST /api/v1/admin/users/{id}/promote` → role=ADMIN
    

### Reservations (user)

- `POST /api/v1/showtimes/{id}/hold` – body: `seat_ids: number[]` → creates reservation with HELD items & `held_expires_at`
    
- `POST /api/v1/reservations/{id}/confirm` – confirms seats if hold not expired; charges payment (mock in MVP), sets `status=CONFIRMED`
    
- `GET /api/v1/reservations/mine` – list user reservations (past & upcoming flags)
    
- `DELETE /api/v1/reservations/{id}` – cancel if upcoming and CONFIRMED (or release HELD)
    

### Admin Reporting

- `GET /api/v1/admin/reports/reservations?from=&to=&movie_id=`
    
- `GET /api/v1/admin/reports/occupancy?from=&to=`
    
- `GET /api/v1/admin/reports/revenue?from=&to=&group_by=day|movie|showtime`
    
