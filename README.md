# 🩸 Blood Bank Management System

> **ஒரு துளி ரத்தம் ஒரு உயிரைக் காப்பாற்றும்**  
> *"A single drop of blood can save a life."*

A full-stack Django blood bank management system with role-based access, LSTM-based AI demand forecasting, intelligent donor matching, real-time notifications, and beautiful dark-themed dashboards.

---

## 🚀 Quick Start

### Prerequisites
- Python 3.10+
- pip
- SQLite (default) **or** MySQL 8+

### 1 — Clone / Extract Project
```bash
cd blood_bank_system
```

### 2 — Create Virtual Environment
```bash
python -m venv venv
source venv/bin/activate        # Linux / macOS
venv\Scripts\activate           # Windows
```

### 3 — Install Dependencies
```bash
pip install -r requirements.txt
```

### 4 — Configure Database

**SQLite (default — no config needed):**  
The project runs out-of-the-box with SQLite.

**MySQL (production):**  
Edit `blood_bank/settings.py` and replace the DATABASES block:
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'blood_bank_db',
        'USER': 'root',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```
Create the MySQL database:
```sql
CREATE DATABASE blood_bank_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 5 — Run Migrations
```bash
python manage.py makemigrations users requests_app donations ai_module dashboard
python manage.py migrate
```

### 6 — Seed Demo Data
```bash
python manage.py seed_demo
```

### 7 — Start Server
```bash
python manage.py runserver
```

Open: **http://127.0.0.1:8000**

---

## 🔐 Demo Credentials

| Role     | Username    | Password   |
|----------|-------------|------------|
| Admin    | `admin`     | `admin123` |
| Donor 1  | `donor1`    | `donor123` |
| Donor 2  | `donor2`    | `donor123` |
| Donor 3  | `donor3`    | `donor123` |
| Hospital | `hospital1` | `hosp123`  |
| Hospital | `hospital2` | `hosp123`  |

---

## ✨ Features

### 🎨 Splash Screen
- 3-second animated blood-drop splash with Tamil motivational quote
- Animated falling drop particles, pulsing glow effect
- Auto-redirects to login with progress bar

### 👤 Authentication & Roles
| Role     | Access                                                     |
|----------|------------------------------------------------------------|
| Admin    | Full system — stock, requests, donors, hospitals, AI       |
| Donor    | Own matches, accept/decline, donation history, leaderboard |
| Hospital | Submit requests, track status, view stock availability     |

### 🏥 Blood Request Workflow
```
Hospital submits request
    │
    ├─ Stock available? ──YES──► Admin reviews
    │                              ├─ Approve ► Deduct stock, notify hospital
    │                              └─ Decline ► Trigger donor matching
    │
    └─ Stock NOT available? ──► Auto donor matching
```

### 🔍 Donor Matching & Scoring
**Eligibility Criteria:**
- Age 18–60
- Last donation > 90 days ago
- Same blood group
- Availability = True

**Eligibility Score (100 pts total):**
| Factor        | Points |
|---------------|--------|
| Age (18–60)   | 20     |
| Last donation | 25     |
| Blood group   | 30     |
| Availability  | 15     |
| Distance (Haversine) | 10 |

**Reliability Score:**
| Action                  | Points |
|-------------------------|--------|
| Accept + Donate         | +10    |
| Accept but not donate   | -15    |
| Decline                 | -2     |
| Frequent donor (≥5)     | +5     |

**Final Score = Eligibility Score + Reliability Score**  
Donors sorted by highest final score.

### 📩 Notification Logic
- **Emergency:** Top 5 donors notified simultaneously → first to accept wins
- **Normal:** Sequential one-by-one → next notified only if previous declines

### 🤖 AI Demand Forecasting
- LSTM-simulated 30-day blood demand prediction per blood group
- Confidence bands (80–120% range)
- Historical vs predicted comparison chart
- 7-day forecast table for all 8 blood groups
- City-level demand heatmap data (Tamil Nadu)

### 📊 Admin Dashboard Charts (Chart.js)
- Blood stock inventory (bar chart, color-coded)
- Monthly donations trend (line chart, 6 months)
- Request status breakdown (doughnut pie)
- This week's activity (bar chart)
- Blood group donation polar area chart
- Top donors leaderboard
- Real-time activity feed
- AI forecast teaser card

---

## 📁 Project Structure

```
blood_bank/
├── blood_bank/             # Django project config
│   ├── settings.py         # All settings
│   ├── urls.py             # Root URL routing
│   └── wsgi.py
│
├── users/                  # Authentication & profiles
│   ├── models.py           # CustomUser, DonorProfile, HospitalProfile
│   ├── views.py            # Login, logout, register, profile, notifications
│   ├── forms.py            # All auth forms
│   ├── urls.py             # /users/* routes
│   ├── urls_splash.py      # /splash/ route
│   ├── admin.py
│   └── management/commands/
│       └── seed_demo.py    # Demo data seeder
│
├── requests_app/           # Blood request workflow
│   ├── models.py           # BloodRequest, BloodStock, DonorMatch, Notification
│   ├── views.py            # Request CRUD, admin approve, donor respond
│   ├── services.py         # Donor matching, scoring, notification logic
│   ├── forms.py
│   ├── urls.py             # /requests/* routes
│   └── admin.py
│
├── donations/              # Donation records
│   ├── models.py           # Donation, ReliabilityScore
│   ├── views.py            # Record, list, certificate, leaderboard
│   ├── forms.py
│   ├── urls.py             # /donations/* routes
│   └── admin.py
│
├── ai_module/              # AI demand forecasting
│   ├── views.py            # LSTM simulation, forecast API, heatmap
│   └── urls.py             # /ai/* routes
│
├── dashboard/              # Role dashboards
│   ├── views.py            # Admin/Donor/Hospital dashboards
│   └── urls.py             # /dashboard/* routes
│
├── templates/              # All HTML templates
│   ├── base.html           # Sidebar layout, topbar, nav
│   ├── users/
│   │   ├── splash.html     # 3-second animated splash screen
│   │   ├── login.html      # Two-panel login with role tabs
│   │   ├── register_donor.html
│   │   ├── register_hospital.html
│   │   ├── profile.html
│   │   └── notifications.html
│   ├── dashboard/
│   │   ├── admin_dashboard.html    # Full charts & stats
│   │   ├── donor_dashboard.html    # Matches, eligibility, history
│   │   ├── hospital_dashboard.html # Requests, stock view
│   │   ├── manage_donors.html
│   │   └── manage_hospitals.html
│   ├── requests_app/
│   │   ├── request_list.html
│   │   ├── request_detail.html
│   │   ├── create_request.html
│   │   ├── donor_requests.html
│   │   └── blood_stock.html
│   ├── donations/
│   │   ├── donation_list.html
│   │   ├── record_donation.html
│   │   ├── donation_detail.html    # Printable certificate
│   │   └── leaderboard.html        # Podium + full table
│   └── ai_module/
│       └── forecast.html           # LSTM forecast + charts
│
├── static/
│   ├── css/
│   │   └── main.css        # Full dark theme, 800+ lines
│   └── js/
│       └── main.js         # Sidebar, tooltips, number animation
│
├── manage.py
└── requirements.txt
```

---

## 🗄️ Database Models

### CustomUser (extends AbstractUser)
- `role` — admin / donor / hospital
- `city`, `state`, `latitude`, `longitude` — for Haversine distance
- `phone`, `address`, `pincode`

### DonorProfile
- `blood_group`, `date_of_birth`, `gender`, `weight`
- `last_donation_date`, `is_available`, `total_donations`
- `accepted_requests`, `completed_donations`, `declined_requests`
- `accepted_but_not_donated` — for reliability scoring
- Methods: `age`, `is_eligible`, `days_since_last_donation`
- Methods: `calculate_eligibility_score()`, `calculate_reliability_score()`, `final_score()`
- Static: `_haversine()` — distance in km

### HospitalProfile
- `hospital_name`, `registration_number`, `hospital_type`
- `contact_person`, `contact_email`, `contact_phone`
- `is_verified`, `bed_count`

### BloodStock
- `blood_group` (unique), `units_available`, `units_reserved`
- `minimum_threshold` — triggers low-stock alerts
- Properties: `is_low`, `effective_available`

### BloodRequest
- `hospital` FK, `blood_group`, `units_required`
- `request_type` — normal / emergency
- `status` — pending / approved / declined / fulfilled / matching / cancelled
- `patient_name`, `patient_age`, `reason`, `required_by`
- `reviewed_by` FK, `reviewed_at`, `admin_notes`
- `units_fulfilled`, `fulfilled_at`, `fulfilled_by_stock`

### DonorMatch
- `request` FK, `donor` FK
- `eligibility_score`, `reliability_score`, `final_score`, `rank`
- `status` — pending / notified / accepted / declined / donated / no_response
- `notified_at`, `responded_at`

### Notification
- `recipient` FK (CustomUser), `title`, `message`
- `notification_type` — 8 types
- `is_read`, `related_request` FK, `related_match` FK

### Donation
- `donor` FK, `request` FK, `match` OneToOne, `hospital` FK
- `blood_group`, `units_donated`, `donation_date`
- `hemoglobin_level`, `blood_pressure`, `pulse_rate`, `temperature`
- `certificate_number` — auto-generated UUID-based
- `is_verified`, `verified_by`

### ReliabilityScore
- `donor` FK, `score_change`, `reason`
- Audit trail for all reliability score changes

---

## 🔧 Upgrading to Real LSTM

Replace `ai_module/views.py` `simulate_lstm_forecast()` with:

```python
import numpy as np
from tensorflow.keras.models import load_model

model = load_model('ai_module/models/lstm_blood_demand.h5')

def predict_lstm(blood_group, days=30):
    # Prepare your historical data as time series
    # Scale, reshape to (1, timesteps, features)
    # Call model.predict(X)
    # Inverse transform and return
    pass
```

---

## 📧 Email Configuration (SMTP)

In `settings.py`, change:
```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST_USER = 'your@gmail.com'
EMAIL_HOST_PASSWORD = 'your-app-password'
```

---

## 🌐 Production Deployment

```bash
# Collect static files
python manage.py collectstatic

# Gunicorn + Nginx recommended
pip install gunicorn
gunicorn blood_bank.wsgi:application --bind 0.0.0.0:8000
```

---

## 📜 License
MIT License — Free to use and modify for educational and commercial purposes.

---

*Built with ❤️ for Tamil Nadu Blood Bank Network*
