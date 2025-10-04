# Plumbing Order App (Local Server Version)

## Backend Setup
```bash
cd backend
cp .env.example .env
nano .env   # update ORDERS_DIR if needed
npm install
npm start
```
Backend runs at http://localhost:4000

## Frontend Setup
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at http://localhost:5173

## Flow
- Customer submits order via frontend.
- Backend generates Excel file and saves it in ORDERS_DIR (default: backend/public/orders).
- File accessible at http://localhost:4000/orders/<filename>.xlsx
