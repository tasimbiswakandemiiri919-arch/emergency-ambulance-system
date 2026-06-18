# Ministry of Health Emergency Ambulance and Patient Care System

A Flask + MySQL web app for public ambulance booking/tracking and an MOH Admin Panel to manage ambulances and bookings.

## Project Structure
- `app.py` — Flask application with public and admin routes
- `templates/` — Jinja2 HTML templates
- `static/css/style.css` — Basic styles
- `static/js/app.js` — UI helpers and tracking polling
- `schema.sql` — MySQL database schema
- `.env.example` — Environment variables template
- `requirements.txt` — Python dependencies

## Prerequisites
- EasyPHP DevServer (MySQL + phpMyAdmin)
- Python 3.10+

## Setup
1. Create the database and tables in phpMyAdmin:
   - Open phpMyAdmin, create a new SQL tab and run the contents of `schema.sql`.
2. Configure environment variables:
   - Copy `.env.example` to `.env` and set values to match your MySQL (host/port/user/password/db name).
3. Install Python dependencies:
```
pip install -r requirements.txt
```
4. Run the Flask app:
```
set FLASK_APP=app.py
python app.py
```
   - The app will start on http://localhost:5000

## Create an Admin User
Option A (quick SQL update after registering a normal user):
1. Register via `/register` in the UI.
2. In phpMyAdmin, run:
```
UPDATE users SET is_admin=1 WHERE username='your_username';
```

Option B (insert directly with hashed password via Python REPL):
```
python -c "from werkzeug.security import generate_password_hash as h; print(h('YourStrongPass'))"
```
Copy the printed hash and insert via SQL:
```
INSERT INTO users (username, password_hash, email, is_admin) VALUES ('admin', '<PASTE_HASH_HERE>', 'admin@moh.gov', 1);
```

## Features Implemented
- Public:
  - User Register/Login/Logout (hashed passwords)
  - Book Ambulance (stores requested transport, details)
  - Track Ambulance by Booking ID (status/ETA, simulated location polling)
  - Services, Tips, MOH info pages
- Admin Panel:
  - Admin Login at `/admin/login`
  - Dashboard stats
  - Pending bookings list; assign available ambulances matching transport type
  - Ambulance management: add/list/update status & location
  - Active bookings: update status lifecycle and ETA
  - Users list with search

## Notes
- Tracking map is simulated via polling `/api/track/<booking_id>`; update `ambulances.current_location` and `bookings.estimated_arrival` via admin to see changes.
- Adjust MySQL host/port for EasyPHP if not default 127.0.0.1:3306.
- For production, set a strong `FLASK_SECRET_KEY` in `.env` and disable `debug=True`.
