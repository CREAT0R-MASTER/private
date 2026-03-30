# 🕷 Spider Panel

## Folder Structure

```
project/
├── backend/
│   ├── app.py            ← Flask server (authentication + APIs)
│   └── requirements.txt  ← Python dependencies
└── frontend/
    ├── login.html        ← Login page
    └── dashboard.html    ← Main analytics dashboard
```

## Setup & Run

```bash
cd backend
pip install -r requirements.txt
python app.py
```

Server runs at: http://localhost:5000

## Login Credentials

| Field    | Value              |
|----------|--------------------|
| Email    | spider@gmail.com   |
| Password | Spider@2006        |

## API Endpoints

| Method | Route                  | Auth | Description          |
|--------|------------------------|------|----------------------|
| GET    | /                      | ✅   | Dashboard            |
| GET    | /login                 | ❌   | Login page           |
| POST   | /api/login             | ❌   | Authenticate         |
| POST   | /api/logout            | ❌   | Logout               |
| POST   | /api/receive           | ❌   | Receive device logs  |
| GET    | /api/devices           | ✅   | List all devices     |
| GET    | /api/logs/<device>     | ✅   | Get device logs      |
| POST   | /api/clear/<device>    | ✅   | Clear device logs    |
| GET    | /api/status            | ❌   | Server status        |

> ✅ = requires login session | ❌ = public (demo.py can still POST to /api/receive freely)
