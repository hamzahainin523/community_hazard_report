# 🛡️ Community Hazard and Health Environmental Reporting System (CHEHRS)

A full-stack web application that empowers civilians to report environmental and community hazards, track their resolution progress, and collaborate with officers and administrators for safer communities.

Built with **PHP**, **MySQL**, **HTML/CSS/JavaScript**, and **Leaflet.js** for interactive maps.

![CHEHRS Logo](assets/images/LOGO.png)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Installation & Setup](#-installation--setup)
- [Default Login Credentials](#-default-login-credentials)
- [Project Structure](#-project-structure)
- [User Roles](#-user-roles)
- [API Endpoints](#-api-endpoints)
- [Optional: Gemini AI Chatbot](#-optional-gemini-ai-chatbot)

---

## ✨ Features

### Civilian Features
- 📝 Submit hazard reports with photo evidence and GPS location
- 📍 Auto-detect location from photo EXIF metadata
- 🗺️ Interactive community hazard map (Leaflet.js)
- 🔍 Track report status with a unique Report ID
- 💬 AI-powered chatbot for guidance (Gemini API)
- ⭐ Rate and review officer responses
- 📎 Append additional evidence to active reports
- 💾 Auto-save report drafts

### Officer Features
- 📋 View and manage assigned cases
- 🔄 Update case status (Investigating → Resolved)
- 📝 Add investigation notes and photos
- 🚨 Create public safety alerts for the community

### Admin Features
- 📊 Analytics dashboard with charts
- 👥 User management (civilians, officers, admins)
- 📌 Assign cases to officers
- 🚫 Ban/unban users and apply strikes
- 📥 Export reports to CSV
- ➕ Create new officer accounts

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **PHP 8.x** | Backend API & server logic |
| **MySQL / MariaDB** | Database |
| **HTML5 / CSS3 / JavaScript** | Frontend |
| **Leaflet.js** | Interactive maps |
| **XAMPP** | Local development server |
| **Google Gemini API** | AI chatbot (optional) |
| **exifr.js** | Client-side photo GPS extraction |

---

## 📌 Prerequisites

Before setting up the project, make sure you have:

1. **XAMPP** installed → [Download XAMPP](https://www.apachefriends.org/download.html)
   - Includes Apache, MySQL/MariaDB, and PHP
   - Works on **Windows**, **macOS**, and **Linux**

---

## 🚀 Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/hamzahainin523/community_hazard_report.git
```

### Step 2: Move to XAMPP's htdocs Folder

Move the cloned folder into your XAMPP's `htdocs` directory:

| OS | htdocs Path |
|----|-------------|
| **Windows** | `C:\xampp\htdocs\` |
| **macOS** | `/Applications/XAMPP/htdocs/` |
| **Linux** | `/opt/lampp/htdocs/` |

```bash
# macOS example:
mv community_hazard_report /Applications/XAMPP/htdocs/

# Windows example (Command Prompt):
move community_hazard_report C:\xampp\htdocs\
```

> **Note:** If you cloned directly into the htdocs folder, you can skip this step.

### Step 3: Start XAMPP

1. Open **XAMPP Control Panel**
2. Start **Apache** ✅
3. Start **MySQL** ✅

### Step 4: Create the Database

1. Open your browser and go to **[http://localhost/phpmyadmin](http://localhost/phpmyadmin)**
2. Click **"New"** on the left sidebar to create a new database
3. Enter the database name: **`hazard`**
4. Set collation to: **`utf8mb4_unicode_ci`**
5. Click **"Create"**

### Step 5: Import the Database Schema

1. In phpMyAdmin, click on the **`hazard`** database you just created
2. Click the **"Import"** tab at the top
3. Click **"Choose File"** and select the file:
   ```
   community_hazard_report/database/hazard_schema.sql
   ```
4. Click **"Go"** to import

This creates all the required tables and inserts a default admin account.

### Step 6: Configure Database Connection

1. Go to the `config/` folder
2. Copy `db.example.php` and rename the copy to **`db.php`**
3. Open `db.php` and update the credentials if needed:

```php
define('DB_HOST', 'localhost');
define('DB_NAME', 'hazard');
define('DB_USER', 'root');     // default XAMPP username
define('DB_PASS', '');         // default XAMPP password (empty)
```

> **Note:** The default XAMPP settings (`root` with no password) should work out of the box.

### Step 7: Create Upload Directories

Create these folders inside the project (if they don't already exist):

```bash
mkdir -p uploads/reports
mkdir -p uploads/evidence
mkdir -p uploads/avatars
mkdir -p uploads/profiles
mkdir -p uploads/alerts
```

### Step 8: Open the Application 🎉

Open your browser and go to:

```
http://localhost/community_hazard_report/
```

You should see the login page!

---

## 🔐 Default Login Credentials

### Admin Account
| Field | Value |
|-------|-------|
| **Email** | `admin@hazardreport.gov.my` |
| **Password** | `admin123` |

### Creating Other Accounts
- **Civilians**: Register through the login page by clicking "Register"
- **Officers**: Created by the Admin from the Admin Dashboard → User Management

---

## 📁 Project Structure

```
community_hazard_report/
├── index.html                 # Login & Registration page
├── config/
│   ├── db.example.php         # Database config template
│   └── gemini.example.php     # Gemini API key template
├── database/
│   └── hazard_schema.sql      # Database schema + admin seed data
├── api/
│   ├── auth/                  # Login, Register, Profile, Password Reset
│   ├── reports/               # CRUD operations for hazard reports
│   ├── admin/                 # Admin-only endpoints
│   ├── officer/               # Officer case management
│   ├── feedback/              # Rating & feedback system
│   ├── map/                   # Map pin data
│   ├── chatbot.php            # Gemini AI chatbot
│   └── locations.php          # Malaysian districts & states
├── civilian/
│   ├── civilian_dashboard.html  # Main civilian interface
│   ├── community_map.html       # Interactive hazard map
│   └── track_report.html       # Track report by ID
├── officer/
│   └── officer_dashboard.html   # Officer case management
├── admin/
│   └── admin_dashboard.html     # Admin control panel
├── assets/                      # Images and static files
├── includes/
│   ├── session.php              # Session management
│   └── helpers.php              # Utility functions
└── uploads/                     # User-uploaded files (not in repo)
```

---

## 👤 User Roles

| Role | Access | How to Create |
|------|--------|---------------|
| **Civilian** | Submit reports, track status, view map, rate officers | Self-registration on login page |
| **Officer** | Manage assigned cases, update status, create alerts | Admin creates via dashboard |
| **Admin** | Full system access, analytics, user management | Pre-seeded in database |

---

## 🔗 API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/login.php` | Login (all roles) |
| POST | `/api/auth/register.php` | Register new civilian |
| GET | `/api/auth/profile.php` | Get current user profile |
| POST | `/api/auth/update_profile.php` | Update profile |
| POST | `/api/auth/forgot_password.php` | Reset password |
| POST | `/api/auth/logout.php` | Logout |

### Reports
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/reports/create.php` | Submit a new report |
| GET | `/api/reports/list.php` | List user's reports |
| GET | `/api/reports/details.php` | Get report details |
| GET | `/api/reports/track.php` | Track report by ID |
| POST | `/api/reports/append_evidence.php` | Add evidence to report |
| GET | `/api/reports/community_list.php` | Community reports feed |

### Officer
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/officer/my_cases.php` | Get assigned cases |
| POST | `/api/officer/update_case.php` | Update case status |
| POST | `/api/officer/create_alert.php` | Create safety alert |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/dashboard_stats.php` | Dashboard statistics |
| GET | `/api/admin/analytics.php` | Analytics data |
| GET | `/api/admin/users.php` | List all users |
| POST | `/api/admin/assign_case.php` | Assign case to officer |
| POST | `/api/admin/create_officer.php` | Create officer account |
| POST | `/api/admin/ban_user.php` | Ban/unban user |
| POST | `/api/admin/delete_report.php` | Delete/reject report |

---

## 🤖 Optional: Gemini AI Chatbot

The system includes an AI chatbot powered by Google Gemini that helps civilians with reporting guidance.

### To enable it:

1. Get a free API key at [Google AI Studio](https://aistudio.google.com/apikey)
2. Copy `config/gemini.example.php` to `config/gemini.php`
3. Paste your API key:

```php
define('GEMINI_API_KEY', 'your-api-key-here');
```

> The chatbot is optional — the rest of the system works fine without it.

---

## 📄 License

This project was developed for academic purposes.

---

## 👨‍💻 Developer

**Hamza Hainin** — [GitHub](https://github.com/hamzahainin523)
