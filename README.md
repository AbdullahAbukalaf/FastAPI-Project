# ⚡ FastAPI Project

A lightweight, modern backend built with **FastAPI** and **Async SQLAlchemy**, featuring **ImageKit.io** integration for media uploads.

This project serves as a clean starting point for building scalable APIs — perfect for learning, portfolio use, or expanding into production with AWS (S3, RDS, etc.).

---

## 🚀 Features

✅ Async database using **SQLAlchemy + aiosqlite**  
✅ File & image uploads via **ImageKit.io SDK**  
✅ Auto-creation of database tables on startup  
✅ Organized project structure (app/db/models/routers)  
✅ Async endpoints with proper exception handling  
✅ Environment-based configuration using `.env`  
✅ Ready for CORS, pagination, and future AWS expansion  

---

## 🧱 Tech Stack

| Layer | Technology |
|:------|:------------|
| Framework | [FastAPI](https://fastapi.tiangolo.com/) |
| Database | SQLite (async, via `aiosqlite`) |
| ORM | SQLAlchemy 2.0 (Declarative + async session) |
| Media Storage | [ImageKit.io](https://imagekit.io/) |
| Environment | python-dotenv / pydantic-settings |
| Server | Uvicorn (ASGI) |

---

## 📂 Project Structure

FastAPI-Project/
│
├── app/
│ ├── init.py
│ ├── app.py # Main FastAPI app
│ ├── db.py # DB engine + Post model
│ ├── images.py # ImageKit client instance
│ ├── schemas.py # Pydantic schemas (for strict responses)
│ └── ... # (add routers/ in future)
│
├── .env.example # Example environment config
├── pyproject.toml # Dependencies & metadata
├── requirements.txt # Optional pip installation file
├── README.md # You are here
└── test.db # Local SQLite database (auto-created)


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repo
```bash
git clone https://github.com/AbdullahAbukalaf/FastAPI-Project.git
cd FastAPI-Project

Create a virtual environment
python -m venv .venv

Activate it
# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

Install dependencies
uv sync
pip install -r requirements.txt

```
```
