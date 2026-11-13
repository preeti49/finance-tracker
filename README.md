# Finance-Tracker


A full-stack personal finance tracking web app built from scratch with Flask, SQLite, and vanilla JavaScript.

## Features
- Secure user authentication (signup/login) with hashed passwords
- Session-based access control
- Add, view, and delete income/expense transactions
- Dashboard with real-time totals and a category-wise spending pie chart (Chart.js)
- Custom rule-based auto-categorization engine — detects transaction category from description text
- Auto-generated spending insights (month-over-month comparison, top category)

## Tech Stack
- **Backend:** Python, Flask, Flask-SQLAlchemy
- **Database:** SQLite
- **Frontend:** HTML, CSS, JavaScript, Chart.js

## Setup
1. Clone the repo
2. Create a virtual environment: `python -m venv venv`
3. Activate it, then install dependencies: `pip install -r requirements.txt`
4. Create a `.env` file with `SECRET_KEY=your_own_key` and `FLASK_DEBUG=1`
5. Run: `python app.py`
6. Visit `http://127.0.0.1:5001`
