# School Portal Auth

Authentication and role-based access control (RBAC) modules for a PHP school portal.

## Files Included

* `config.php` — Database and application configuration.
* `auth_check.php` — Session and role/permission verification middleware.
* `login.php` — User sign-in handler and view.
* `register.php` — New account registration handler and view.
* `nav.php` — Role-aware navigation bar.
* `logout.php` — Session destruction and redirect on sign-out.

## Local Setup (XAMPP)

1. Start **Apache** and **MySQL** from the XAMPP Control Panel.
2. Place the project files inside your portal directory (e.g., `C:\xampp\htdocs\school_portal`).
3. Import your database schema/tables in `phpMyAdmin` (if applicable).
4. Update `config.php` with your local database credentials.
5. Open the portal in your browser and test login, registration, route protection (`auth_check.php`), and logout.

## Security Notes

* Keep real database credentials and secrets out of version control; use a `.gitignore` rule for local `config.php` overrides when working from Git.
* Ensure passwords are hashed using `password_hash()` / `password_verify()` and queries use prepared statements.
*
