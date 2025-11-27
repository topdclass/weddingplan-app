# Wedding Planning PWA (EL10)

A Progressive Web App for managing wedding volunteers, donations, and events.

## Features
- **PWA**: Installable on mobile/desktop, offline support.
- **Member Portal**: Dashboard, Donations, Pre-wedding Gallery.
- **Admin Panel**: Manage items, causes, generate pre-wedding images, view stats.
- **Image Generation**: Automatically overlays wedding date on uploaded photos.
- **Zoom Integration**: Virtual attendance links.

## Setup Instructions

1.  **Database Setup**:
    -   Create a MySQL database named `wedding_pwa_db`.
    -   Import `schema.sql` into the database.
    -   Default Admin User:
        -   Email: `admin@wedding.com`
        -   Password: `password123`

2.  **Configuration**:
    -   Edit `includes/db_connect.php` if your database credentials differ from default (root/empty).

3.  **Running**:
    -   Host the project on a LAMP stack (XAMPP, WAMP, or Linux server).
    -   Ensure `assets/uploads` and `assets/uploads/generated` are writable.
    -   Access `http://localhost/WEDDING/` in your browser.

4.  **PWA**:
    -   Serve over HTTPS (or localhost) to enable Service Worker and PWA installation.

## API Endpoints
-   `POST /api/login.php`
-   `POST /api/register.php`
-   `POST /api/admin/upload_prewed.php`
-   `GET /api/admin/stats.php`

## Tech Stack
-   Frontend: HTML5, Vanilla CSS/JS
-   Backend: PHP 7.4+
-   Database: MySQL
