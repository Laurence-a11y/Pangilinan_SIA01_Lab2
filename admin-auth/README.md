# SIA01 Laboratory 2: Admin Authentication

Laurence R. Pangilinan, BSIT-3A

A small PHP and MySQL admin portal with signup, login, logout, password reset and an audit dashboard. It follows the reference code in Appendix A of the lab handout. Use synthetic accounts only (addresses ending in `@university.example`).

## Requirements

PHP 8.1+ with `pdo_mysql` (and `pdo_sqlite` for the tests), and MySQL 8 or MariaDB.

## Run

    mysql -u root -p -e "CREATE DATABASE sia01_admin CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
    php -S 127.0.0.1:8080
    php tests/run.php

Open http://127.0.0.1:8080/. Tables are created from `schema.sql` on the first request. Connection defaults are 127.0.0.1, database `sia01_admin`, user `root`, empty password. Override them with `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASS`.

## Files

| Group | Files | Role |
|---|---|---|
| Data | `schema.sql`, `db.php` | Create the three tables and open a PDO connection |
| Rules | `helpers.php`, `auth.php` | Validation, CSRF, escaping, sessions, audit, accounts and reset tokens |
| Pages | `signup`, `login`, `forgot`, `reset`, `admin`, `logout`, `index` | Read the request and show the result |
| Shared | `bootstrap.php`, `layout.php`, `style.css` | Includes, security headers, page frame |
| Tests | `tests/run.php`, `tests/schema.sqlite.sql` | 16 unit tests on an in-memory SQLite copy of the schema |

## Known limitations

- A password reset does not end sessions already open elsewhere.
- The reset link is shown on the page because there is no mail server. This reveals which addresses have accounts.
- Duplicate signup also confirms that an address is registered.
- The reset token is in the URL, so it can appear in browser history and server logs.
- `php -S` serves every file in the folder, including `schema.sql`. A real deployment needs a separate public folder.
