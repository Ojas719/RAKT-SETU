# RAKT SETU - Emergency Blood Donor Finder 🩸

RAKT SETU is a life-saving platform designed to connect blood donors with patients in critical need instantly. By leveraging real-time matching, it minimizes delays and maximizes survival rates during emergencies.

---

## 🚀 Key Features

This project implements 5 critical features for the MVP:

### 1. **Enhanced Hover Dropdown + Emergency Request System**
- **Smart Navigation**: Smooth slide-down menus for quick access to key sections.
- **Emergency Request Modal**: A dedicated form for urgent blood requests with built-in priority scoring (Normal, Urgent, Critical).
- **Backend Logic**: Server-side validation ensures request integrity and prioritizes critical cases.

### 2. **Profile Popup After Login**
- **User Dashboard**: A personalized popup accessible from the navbar showing user details.
- **Secure Authentication**: Integrated with Django's session-based authentication to securely display user-specific data.
- **Role Awareness**: dynamically shows information relevant to Donors, Hospitals, or Patients.

### 3. **Premium Logo & Branding**
- **Modern Identity**: New logo implementation with a clean, medical-grade aesthetic.
- **Visual Effects**: Custom CSS for hover glows and container styling to enhance brand trust.

### 4. **Hospital Blood Stock Management**
- **Hospital Dashboard**: Exclusive access for hospital staff to manage inventory.
- **Smart Validation**: Automatically rejects blood stock entries older than 35 days (shelf-life logic).
- **Real-time Updates**: Instant feedback on stock addition and listing.

### 5. **Mandatory CBC PDF Upload for Donors**
- **Verified Donors**: Registration requires a mandatory CBC report upload (PDF format, max 5MB).
- **Security**: Backend validation ensures only valid PDF files are accepted, preventing spam or malicious uploads.
- **Compliance**: Ensures donors meet initial health screening criteria.

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, Vanilla JavaScript (ES6+), CSS3 (Custom Animations).
- **Backend**: Django & Django REST Framework (Python).
- **Database**: SQLite (Default) / MySQL (Production-ready configuration).
- **Authentication**: Session Authentication & Basic Auth.

---

## 📂 Project Structure

```bash
ALPHA/
├── Backend/                 # Django Backend
│   ├── manage.py            # Entry point
│   ├── raktsetu_backend/    # Project settings & URL configuration
│   └── core/                # Main application logic
│       ├── models.py        # Database models (EmergencyRequest, BloodStock, UserProfile)
│       ├── views.py         # API endpoints
│       ├── serializers.py   # Data validation & serialization
│       └── urls.py          # API routes
│   └── media/               # User uploaded files (CBC reports)
│
├── Frontend/                # Client-side Application
│   ├── index.html           # Main UI entry point
│   └── assets/
│       ├── css/             # Stylesheets & Animations
│       ├── js/              # Application Logic & API Integration
│       └── images/          # Assets & Logos
```

---

## ⚡ Deployment & Usage

### Prerequisites
- Python 3.10+
- Pip (Python Package Manager)

### 1. Backend Setup
Navigate to the backend directory:
```bash
cd Backend
```

Install dependencies: 
```bash
pip install -r requirements.txt
# If requirements.txt is missing, install manually:
# pip install django djangorestframework django-cors-headers pymysql
```

Apply database migrations:
```bash
python manage.py makemigrations
python manage.py migrate
```

Run the server:
```bash
python manage.py runserver
```
*The API will be available at `http://127.0.0.1:8000/api/`*

### 2. Frontend Setup
1.  Open `Frontend/index.html` in your browser.
2.  (Optional) Use a local server like Live Server for VS Code for a better experience.

---

## 🧪 Testing the Features

### User Registration
- **Donor**: Go to "Become a Donor" -> "Register Now". Fill the form and upload a **PDF** file.
- **Hospital**: Use the prompt in the Login modal to sign up as a Hospital.

### Authentication
- Use the Login modal to sign in with your registered email and password.
- Verify the **Profile Popup** by clicking your name in the navbar.

### Emergency Request
- Click "Request Blood" on the hero section.
- Fill the form. The system will auto-calculate priority based on your input.

### Hospital Dashboard
- Login as a **Hospital**.
- Scroll down to the "Hospital Dashboard" section.
- Try adding blood stock. *Note: Dates older than 35 days will be rejected.*

---

## 🔒 Security Notes
- **CSRF Protection**: Enabled for all POST requests.
- **Input Validation**: Strict typing and file validation on the backend.
- **Authentication**: Unauthorized access to hospital features is blocked server-side.

---

*© 2024 RAKT SETU. Code saved on 2026-02-12.*
