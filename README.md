[![CI](https://github.com/harshith1432/PG-Smart-Utility-Tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/harshith1432/PG-Smart-Utility-Tracker/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python](https://img.shields.io/badge/python-3.12-blue.svg)

﻿# 🏢 PG Smart Utility Tracker

A complete real-time web application designed for PG/hostel members to check and update the status of shared utilities (Washing Machine, Bathroom, Geyser, etc.) in real time.

🎯 **Objective**: Eliminate conflicts by providing visibility into resource availability and usage duration.

---


## ✨ Features

- **Real-Time Dashboard**: Automatically refreshes every 10 seconds to show the latest status.
- **Smart Timer Logic**: Washing machine includes a countdown timer and "Free at" time calculation.
- **Identify Users**: See who updated a utility and what room they are from.
- **Session Management**: Logout and switch users easily.
- **Responsive UI**: Optimized for mobile and desktop with a modern dark-mode aesthetic.

---

## 🛠 Tech Stack

- **Backend**: Python, Flask, Flask-SQLAlchemy
- **Frontend**: HTML5, CSS3 (Modern Glassmorphism), Vanilla JavaScript
- **Database**: PostgreSQL (via Neon DB)
- **Environment**: Python-dotenv for secure configuration

---

## 🔌 API Endpoints (REST)

### 1. Get All Statuses
**Endpoint**: `GET /status`  
**Description**: Returns a JSON list of all utilities and their current states.

### 2. Update Utility Status
**Endpoint**: `POST /update`  
**Body (JSON)**:
```json
{
  "name": "Washing Machine",
  "status": "In Use",
  "duration": 30,
  "updated_by": "Harshith (Room 101)"
}
```
**Description**: Updates the status. For the Washing Machine, providing a `duration` will automatically calculate the `free_at` time.

---

## 🗄 Database Schema (PostgreSQL)

| Column | Type | Description |
|---|---|---|
| `id` | Integer | Primary Key |
| `name` | String(100) | Unique name of the utility |
| `status` | String(50) | Current state (Free, In Use, ON, etc.) |
| `free_at` | DateTime | Timestamp when the resource becomes free (Optional) |
| `updated_by` | String(100) | Name and room of the last person to update |
| `last_updated` | DateTime | Auto-updating timestamp |

---

## 📂 Project Structure

```text
pg-utility-tracker/
│
├── app.py              # Main Flask Backend & DB Models
├── static/
│   ├── style.css       # Design system & Animations
│   └── script.js       # Real-time polling & UI logic
├── templates/
│   └── index.html      # Mobile-friendly dashboard
└── .env                # Database Configuration
```

---

## 🛠 Installation & Setup

1. **Clone the Repo**:
   ```bash
   git clone https://github.com/harshith1432/PG-Smart-Utility-Tracker.git
   cd PG-Smart-Utility-Tracker
   ```

2. **Initialize Environment**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # venv\Scripts\activate on Windows
   pip install flask flask-sqlalchemy psycopg2-binary python-dotenv
   ```

3. **Configure Database**:
   Create a `.env` file:
   ```env
   DATABASE_URL=postgresql://your_db_connection_string
   ```

4. **Run Server**:
   ```bash
   python app.py
   ```

---

## 📜 Functional Logic

- **Auto-Timer**: When a Washing Machine is set to "In Use", the backend calculates the expected free time. If a user polls the status AFTER that time has passed, the system automatically marks it as "Free" and updates the status for everyone.
- **Poll Rate**: The frontend polls the `/status` endpoint every 10 seconds to ensure the dashboard reflects changes made by other residents immediately.

---

## 🤝 Contributing
Feel free to fork this project and submit PRs for any improvements or new features!

## 📄 License
MIT License - Created with 💙 by Harshith.

