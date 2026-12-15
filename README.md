# OPD Management System — Version 2

A Flask and SQLite hospital management prototype with patient registration, doctor appointment scheduling, doctor dashboards, bed availability and inventory-manager access.

## Features
- Patient registration and login
- OPD appointment booking
- Doctor registration protected by an administrator-issued registration code
- Doctor dashboard
- Bed availability overview
- Inventory-manager login and inventory view

## Technology Stack
- Python, Flask and SQLite
- HTML, CSS, JavaScript and Jinja templates
- Werkzeug password hashing

## Demo Login

The database initialization script seeds two sample doctors:

| Role | Login ID | Password |
|---|---|---|
| Doctor | Dr. Sharma | `doctor123` |
| Doctor | Dr. Patel | `doctor123` |

The doctor login form uses the doctor's **name**, not a doctor ID.

- **Patient:** No patient demo account is seeded. Register a patient account through the application.
- **Inventory manager:** No fixed credentials are shipped. Configure `INVENTORY_MANAGER_ID` and `INVENTORY_MANAGER_PASSWORD` in the server environment. Use a password of at least 12 characters.
- **Doctor registration:** Set `DOCTOR_REGISTRATION_CODE` privately to allow authorized doctor registration.

**Demo-only warning:** The seeded doctor password is intentionally simple for local demonstrations. Change/remove demo credentials before any public deployment. The `init_db.py` script deletes and recreates the local database; running it will erase existing records. Never run it against data you need to preserve.

## Run Locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python init_db.py
python app.py
```

Open `http://127.0.0.1:5000`.

## Environment Variables
- `SECRET_KEY`: Required strong Flask secret in production.
- `DOCTOR_REGISTRATION_CODE`: Private code for authorized doctor registration.
- `INVENTORY_MANAGER_ID`: Inventory manager login ID.
- `INVENTORY_MANAGER_PASSWORD`: Inventory manager password (minimum 12 characters).

## Security Notes
Educational prototype only. Do not store real patient data or expose the demo doctor account on a public deployment.
