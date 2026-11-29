<p align="center">
  <img src=".github/readme/banner.svg" alt="Homely" width="100%"/>
</p>

<h1 align="center">Homely</h1>

<p align="center"><b>Intelligent residential operations platform for complaints, staff and residents</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=white" alt="React"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
</p>

<p align="center">
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-problem-statement">Problem</a> •
  <a href="#-solution">Solution</a> •
  <a href="#-workflow">Workflow</a> •
  <a href="#-code-snippet">Code</a> •
  <a href="#-getting-started">Getting Started</a>
</p>

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | FastAPI, JWT role-based auth |
| **Frontend** | React |
| **Notifications** | Email (Resend) |
| **Deploy** | Docker |

## ❗ Problem Statement

> Apartment complaints get lost in WhatsApp groups and registers. Residents do not know the status and admins cannot track staff work.

## 💡 Solution

Homely gives residents a portal to raise complaints with media, admins a dashboard to assign staff, and everyone a status timeline with email updates.

## 🔄 Workflow

<p align="center">
  <img src=".github/readme/workflow.svg" alt="Workflow diagram" width="100%"/>
</p>

<details>
<summary><b>Step by step</b></summary>

1. Resident raises complaint
2. Upload photos
3. Admin reviews dashboard
4. Assign to staff
5. Staff updates status
6. Resident notified by email

</details>

## 🧩 Code Snippet

From [`backend/app/config.py`](backend/app/config.py):

```python
class Settings(BaseSettings):
    PROJECT_NAME: str = "Society Maintenance Complaint Tracker"
    API_V1_STR: str = "/api"
    SECRET_KEY: str = "supersecret_jwt_key_society_tracker_2026_secure_key_change_in_production"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 60 * 24  # 24 hours
    
    # Database
    DATABASE_URL: str = "sqlite:///./complaint.db"
    
    # Uploads
    UPLOAD_DIR: str = os.path.join(os.path.dirname(os.path.dirname(os.path.abspath(__file__))), "uploads")
    MAX_FILE_SIZE_MB: int = 10
    
    # Email notifications (Resend)
    RESEND_API_KEY: Optional[str] = None
    FROM_EMAIL: str = "onboarding@resend.dev"
    EMAIL_ENABLED: bool = False
    
    # Default overdue threshold in days
    DEFAULT_OVERDUE_DAYS: int = 7
```

## 🚀 Getting Started

```bash
git clone https://github.com/chyk2468/Homely.git
cd Homely
docker compose up --build
```

## 📸 Screenshots

<p align="center">
  <img src="Images/01_admin_dashboard.png" alt="01_admin_dashboard.png" width="48%"/>
  <img src="Images/07_admin_profile.png" alt="07_admin_profile.png" width="48%"/>
  <img src="Images/02_complaints_registry.png" alt="02_complaints_registry.png" width="48%"/>
  <img src="Images/03_manage_complaint_modal.png" alt="03_manage_complaint_modal.png" width="48%"/>
</p>

## 📁 Project Structure

```text
Homely/
├── assets/  (6 files)
├── backend/  (42 files)
├── docs/  (2 files)
├── frontend/  (59 files)
├── Images/  (7 files)
├── architecture.html
├── docker-compose.yml
├── README.md
├── render.yaml
├── start.bat
├── stop.bat
└── SYSTEM_DESIGN.md
```

---

<p align="center">Built by <a href="https://github.com/chyk2468"><b>@chyk2468</b></a> · ⭐ Star this repo if it helped you</p>
