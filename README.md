# Solar Panel Cleaning — Operations Platform

A full-stack operations app for a solar-panel cleaning business in Karachi. It manages clients, schedules workers to cleaning jobs based on their availability and area, and tracks the business's expenses and reports.

## Features
- **Clients**: panel count, price per clean, address with geocoordinates and area
- **Workers**: weekly availability grid (day × time slot), home area, availability lookup
- **Bookings**: create, update and delete cleaning jobs, including recurring bookings
- **Reports**: expenses, daily accounts and salaries, with spreadsheet-style views
- **Auth**: JWT login for admins
- Database schema managed with Alembic migrations

## Tech stack
**Backend:** Python, Flask, SQLAlchemy, Flask-Migrate (Alembic), Flask-JWT-Extended
**Frontend:** React (Vite), Redux Toolkit + redux-persist, React Router, TanStack Table, Ant Design, Bootstrap
**Deploy:** Vercel (frontend)

## Project structure
```
solar-cleaning/
├── backend/
│   ├── app/models/      # client, worker, booking, schedule, expense, salary, daily account
│   ├── app/routes/      # auth, clients, workers, bookings, reports
│   ├── migrations/      # Alembic migrations
│   └── run.py
└── frontend/src/
    ├── features/        # Redux slices: auth, clients, workers, bookings, reports
    └── components/      # pages: bookings, clients, workers, reports, search
```

## Running locally
```bash
# backend
cd solar-cleaning/backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# create app/config/.env with DATABASE_URI, SECRET_KEY, JWT_SECRET_KEY
flask db upgrade
python run.py

# frontend
cd ..
npm install
npm run dev
```
