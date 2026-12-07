# Tropa Ambagan

## Setup (XAMPP / Laragon / WAMP)
1. Copy this whole folder into your web root, e.g. `C:\xampp\htdocs\tropa_ambagan`.
2. Start Apache and MySQL, open phpMyAdmin, go to **Import** and import `database/001_schema.sql`
   (if you already have an old `tropa_ambagan` database, drop it first).
3. Check the DB settings in `config/config.php`.
4. Open `http://localhost/tropa_ambagan/login.php`

The base URL is detected automatically, so the folder name doesn't matter.

## First login
- Username: `admin`
- Password: `Admin@12345`  (change it right away)

## Structure
- `config/`   settings, database, helpers, CSRF, auth, activity log (all loaded via `bootstrap.php`)
- `includes/` shared layouts (admin sidebar layout and public layout)
- `admin/`    dashboard, members, contributions, expenses, events, transactions, activity logs
- `database/` schema + seed admin
