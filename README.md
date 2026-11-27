# sharenhanh.com-getlink

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-5.x-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-3%20%2F%204-563D7C?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

A lightweight PHP and MySQL URL shortener and countdown redirect ("getlink") web application featuring a focus-aware wait timer, server-side anti-bypass token validation, interstitial ad banner slots, and a session-protected admin panel.

## Key Features

- **Focus-Aware Countdown Redirect**: Displays a configurable countdown (`WAIT_TIME`, default 15 seconds) that pauses when the browser tab loses focus (`blur`) and resumes when active (`focus`), then redirects automatically or reveals a fallback button.
- **Server-Side Anti-Bypass Validation**: Generates per-request randomized session tokens and POST parameter keys (`xu-ly-getlink.php`) and enforces the minimum elapsed wait time server-side in `check.php` before returning the destination URL.
- **Interstitial Ad Banner Layout**: Renders configurable banner slots via `quang-cao.php` on the countdown page (`index.php`).
- **Session-Based Admin Authentication**: Protects management routes (`add.php`, `list.php`, `del.php`) with `kiem-tra-login.php`, using credentials and a session salt configured in `config.php`.
- **Link Management Dashboard**: Create shortened links with auto-generated or custom 6-character IDs (`add.php`), browse entries in a paginated table (`list.php`), and delete links (`del.php`).

## Tech Stack

- **Backend**: PHP (legacy `mysql_*` extension)
- **Database**: MySQL (UTF-8)
- **Frontend**: HTML5, CSS3, JavaScript, jQuery (3.2.1 / 3.3.1), Bootstrap (3.3.7 / 4.1.1)

## Project Structure

```text
sharenhanh.com-getlink/
├── config.php              # App constants, wait time, DB config, and admin credentials
├── index.php               # Public countdown redirect page with AJAX link resolution
├── xu-ly-getlink.php       # Session token, random key, and timestamp initializer
├── check.php               # Server-side token & elapsed wait-time validator (target of POST /validation)
├── quang-cao.php           # Interstitial advertisement banner markup included in index.php
├── login.php               # Admin login page
├── loginsm.php             # Admin login form submission handler
├── kiem-tra-login.php      # Admin session guard included by protected pages
├── add.php                 # Admin form to create new shortened links
├── list.php                # Paginated admin listing of stored links
├── del.php                 # Admin endpoint to delete a link by numeric ID
├── libraries/
│   ├── database.php        # MySQL database wrapper class
│   ├── linkProcess.php     # Link CRUD queries (Link class)
│   └── userProcess.php     # User database class stub
├── css/
│   ├── style.css           # Countdown page styles
│   └── custom.css          # Admin login page styles
└── js/
    └── new.txt             # Unobfuscated draft of the countdown & AJAX redirect script
```

## Prerequisites

- **PHP 5.x** with the legacy `mysql` extension enabled (the database wrapper in `libraries/database.php` uses `mysql_connect` / `mysql_query`, which were removed in PHP 7.0)
- **MySQL** server
- **Web server** (e.g., Apache with `mod_rewrite`, or Nginx)

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/trinhbiendich/sharenhanh.com-getlink.git
cd sharenhanh.com-getlink
```

### 2. Create the MySQL Database and Table

Create a database matching `DB_NAME` (default: `db_shortlink`) and a `links` table matching the columns queried by `libraries/linkProcess.php` and `list.php`:

```sql
CREATE DATABASE IF NOT EXISTS db_shortlink CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE db_shortlink;

CREATE TABLE links (
    id INT AUTO_INCREMENT PRIMARY KEY,
    uuid VARCHAR(64) NOT NULL UNIQUE,
    target TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Configure `config.php`

Edit `config.php` with your environment settings and replace the default credentials and secrets before deploying:

```php
define("DATA_KEY", "your_unique_session_data_key");
define("SALT", "your_random_salt_string");
define("WAIT_TIME", 15);               // Countdown duration in seconds
define('ROOT_PATH', __DIR__);

define('DB_HOST', '127.0.0.1');
define('DB_USER', 'your_db_user');
define('DB_PASS', 'your_db_password');
define('DB_NAME', 'db_shortlink');

define('LOGIN_USERNAME', 'your_admin_user');
define('LOGIN_PASSWORD', 'your_admin_password');

define('LINK_TABLE_NAME', 'links');
define('LINK_LIST_LIMIT', 5);          // Items per page in list.php
define('SITE_ROOT', 'https://your-domain.com/');
```

### 4. Configure URL Rewriting

The application expects clean URLs for validation (`POST /validation` → `check.php`), admin creation (`/add` → `add.php`), and shortened links (`/<uuid>` → `index.php?id=<uuid>`). For Apache, add a `.htaccess` file in the project root:

```apache
RewriteEngine On
RewriteRule ^validation$ check.php [L]
RewriteRule ^add$ add.php [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^([A-Za-z0-9_-]+)$ index.php?id=$1 [L,QSA]
```

## Usage

- **Admin Login**: Visit `/login.php` and sign in with the credentials defined in `config.php`.
- **Create a Short Link**: After logging in, use `/add.php` (or `/add`) to generate a random 6-character ID (or enter a custom ID) and save the target URL.
- **Manage Links**: Open `/list.php` to view paginated links and delete entries via `del.php?id=<id>`.
- **Resolve a Short Link**: Share `<SITE_ROOT><uuid>` (or `index.php?id=<uuid>`). Visitors wait for `WAIT_TIME` seconds on the active tab before `check.php` validates the session and redirects to the target URL.
- **Customize Banners**: Update the ad slot HTML in `quang-cao.php`.

> **Note**: UI labels and error messages are in Vietnamese, and `libraries/database.php` targets legacy PHP 5.x `mysql_*` APIs.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
