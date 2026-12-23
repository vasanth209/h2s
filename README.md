# IndianOil H2Sentry – Mobile UI + Backend

This is a starter prototype with a mobile-first React frontend and FastAPI backend.

## Demo login
- Employee ID: `EMP1024`
- PIN: `1234`
- Admin demo account: `ADMIN001` / `admin123` (admin UI is not yet implemented)

## 1. Start backend (Windows)
Open CMD in the `backend` folder:

```cmd
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

API docs: http://127.0.0.1:8000/docs

## 2. Start frontend
Open a second CMD in the `frontend` folder:

```cmd
npm install
npm run dev
```

Open the local URL shown by Vite (usually http://localhost:5173).

## 3. Phone testing on same Wi-Fi
Run frontend with `npm run dev -- --host 0.0.0.0`. Find your laptop IPv4 using `ipconfig`.
Open `http://LAPTOP-IP:5173` on the phone. Update API in `frontend/src/main.jsx` from `127.0.0.1` to `http://LAPTOP-IP:8000`, and allow Python through Windows Firewall if prompted.

## Current prototype scope
- Employee login (demo credentials)
- Mobile-first home dashboard
- Camera/gallery image upload
- Scan history, notification list, monthly summary
- SQLite storage

## Important safety and security limitations
The scan endpoint currently creates a **random demonstration visual index**. It does not detect H2S, calculate ppm or ppm-min, or determine whether a workplace is safe. Do not use it for real safety decisions. Actual exposure monitoring requires validated wristband chemistry, laboratory calibration against reference gas instrumentation, and approved personal/area H2S detectors.

Demo credentials are hard-coded and passwords are not production-secure. Before real deployment, implement proper password hashing, authentication tokens, role-based access, HTTPS, encrypted medical records, audit logging, consent, and data retention controls.

SMS delivery is not yet connected. It needs a verified SMS provider account, API credentials, consent, and an approved recipient list. The backend currently creates in-app notifications for high demo scores.
