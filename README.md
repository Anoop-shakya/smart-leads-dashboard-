# Smart Leads Dashboard

A full-stack Lead Management Dashboard built with the MERN stack + TypeScript.

## Tech Stack
- **Frontend**: React 18, TypeScript, TailwindCSS, React Query, Zustand
- **Backend**: Node.js, Express 5, TypeScript, MongoDB + Mongoose
- **Auth**: JWT + bcrypt
- **Infra**: Docker + Docker Compose

## Features
- JWT authentication with role-based access (Admin / Sales)
- Full CRUD for leads
- Filter by status + source + search by name/email (all combinable)
- Sort by latest/oldest
- Backend pagination (10 per page)
- Debounced search (400ms)
- CSV export (admin only)
- Dark mode toggle
- Responsive UI

---

## Setup Instructions

### Option 1 — Local (Recommended for development)

**Prerequisites:** Node.js 20+, MongoDB running on port 27017

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/smart-leads-dashboard.git
cd smart-leads-dashboard

# 2. Backend
cd server
cp .env.example .env        # edit JWT_SECRET to any random string
npm install
npm run dev                 # runs on http://localhost:5000

# 3. Frontend (new terminal)
cd ../client
npm install
npm run dev                 # runs on http://localhost:5173
```

Open **http://localhost:5173**

---

### Option 2 — Single URL (Production-like)

```bash
# Build frontend
cd client && npm install && npm run build

# Run backend (serves frontend too)
cd ../server
cp .env.example .env
npm install
node dist/index.js
```

Open **http://localhost:5000**

---

### Option 3 — Docker

```bash
# Copy and edit env
cp server/.env.example server/.env   # set JWT_SECRET

docker-compose up --build
```

Open **http://localhost**

---

## Environment Variables

See `server/.env.example`:

```
PORT=5000
MONGO_URI=mongodb://localhost:27017/smart-leads
JWT_SECRET=your_jwt_secret_here
CLIENT_URL=http://localhost:5173
```

---

## API Documentation

See [API_DOCS.md](./API_DOCS.md)

---

## Roles

| Action | Admin | Sales |
|--------|-------|-------|
| Create lead | ✅ | ✅ |
| Edit own lead | ✅ | ✅ |
| Edit any lead | ✅ | ❌ |
| Delete lead | ✅ | ❌ |
| Export CSV | ✅ | ❌ |

---

## Deployment

### Backend — Render.com (free)
1. Go to https://render.com → New Web Service
2. Connect your GitHub repo
3. Root directory: `server`
4. Build command: `npm install && npm run build`
5. Start command: `node dist/index.js`
6. Add environment variables from `.env.example`

### Frontend — Vercel (free)
1. Go to https://vercel.com → New Project
2. Connect your GitHub repo
3. Root directory: `client`
4. Framework: Vite
5. Set `VITE_API_URL` to your Render backend URL

### Database — MongoDB Atlas (free)
1. Go to https://cloud.mongodb.com
2. Create free cluster → Get connection string
3. Set as `MONGO_URI` in Render environment variables
