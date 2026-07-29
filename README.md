# 🏎️ APEXGP — Formula 1 Analytics Platform

A full-stack Formula 1 analytics platform built with **Angular 17**, **Node.js/Express**, and **MongoDB Atlas**.

---

## 📁 Project Structure

```
apexgp/
├── backend/          # Node.js + Express API
└── frontend/         # Angular 17 application
```

---

## ⚡ Quick Start

### Prerequisites
- Node.js v18+
- npm v9+
- MongoDB Atlas account (free tier works)
- Angular CLI: `npm install -g @angular/cli@17`

---

## 🔧 Backend Setup

### 1. Install dependencies
```bash
cd backend
npm install
```

### 2. Configure environment
```bash
cp .env.example .env
```

Edit `.env` with your values:
```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/apexgp?retryWrites=true&w=majority
JWT_SECRET=your_super_secret_key_here
JWT_EXPIRES_IN=7d
NODE_ENV=development
```

### 3. Start the backend
```bash
# Development (with auto-reload)
npm run dev

# Production
npm start
```

Backend runs at: `http://localhost:5000`  
Health check: `http://localhost:5000/api/health`

---

## 🎨 Frontend Setup

### 1. Install dependencies
```bash
cd frontend
npm install
```

### 2. Start the frontend
```bash
ng serve
# or
npm start
```

Frontend runs at: `http://localhost:4200`

---

## 🗄️ MongoDB Atlas Setup

1. Go to [https://cloud.mongodb.com](https://cloud.mongodb.com)
2. Create a free cluster
3. Create a database user with read/write access
4. Whitelist your IP address (or use `0.0.0.0/0` for development)
5. Get your connection string and paste it into `.env` as `MONGODB_URI`

---

## 👤 Creating an Admin User

### Option A — Register via UI, then promote in MongoDB Atlas
1. Register normally at `http://localhost:4200/auth/register`
2. In MongoDB Atlas → Browse Collections → `users` collection
3. Find your user and change `"role": "user"` to `"role": "admin"`

### Option B — Seed demo data (recommended)
1. Login or register
2. Navigate to `/admin` (requires admin role — do Option A first)
3. Click **"Seed Sample Data"** button to populate drivers, constructors, and races

---

## 🌐 API Endpoints

### Auth
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login |
| GET | `/api/auth/me` | Get current user |
| PUT | `/api/auth/profile` | Update profile |

### Races
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/races` | Get all races (with filters) |
| GET | `/api/races/upcoming` | Get upcoming races |
| GET | `/api/races/:id` | Get race by ID |
| POST | `/api/races` | Create race (admin) |
| PUT | `/api/races/:id` | Update race (admin) |
| DELETE | `/api/races/:id` | Delete race (admin) |

### Drivers
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/drivers` | Get all drivers |
| GET | `/api/drivers/standings` | Driver standings |
| POST | `/api/drivers` | Create driver (admin) |
| PUT | `/api/drivers/:id` | Update driver (admin) |
| DELETE | `/api/drivers/:id` | Delete driver (admin) |

### Constructors
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/constructors` | Get all constructors |
| GET | `/api/constructors/standings` | Constructor standings |
| POST | `/api/constructors` | Create constructor (admin) |
| PUT | `/api/constructors/:id` | Update (admin) |
| DELETE | `/api/constructors/:id` | Delete (admin) |

### Admin
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/admin/stats` | Platform statistics |
| POST | `/api/admin/seed` | Seed sample data |

---

## 🔐 Authentication Flow

1. User registers/logs in → receives JWT token
2. Token stored in `localStorage` as `apexgp_token`
3. `JwtInterceptor` attaches token to every HTTP request
4. `AuthGuard` protects all authenticated routes
5. `AdminGuard` protects admin-only routes
6. Token expiry triggers auto-logout

---

## 🎨 Features

| Feature | Description |
|---------|-------------|
| 🏠 Dashboard | Stats overview, standings, charts, upcoming races |
| 🗓️ Race Schedule | Full calendar with countdown timers, filters |
| 🏎️ Driver Analytics | Comparison radar charts, standings table |
| 🏁 Constructors | Team cards, bar charts, standings |
| 👤 Profile | Editable user profile with preferences |
| 🔧 Admin Panel | CRUD management, data seeding, stats |

---

## 🛠️ Tech Stack

**Frontend**
- Angular 17 (NgModule architecture)
- Angular Material 17
- ng2-charts + Chart.js
- SCSS with CSS Variables

**Backend**
- Node.js + Express.js
- MongoDB Atlas + Mongoose
- JWT Authentication
- bcryptjs

---

## 🚨 Troubleshooting

**`ng serve` errors about modules not found**
```bash
cd frontend && npm install
```

**MongoDB connection refused**
- Verify your `MONGODB_URI` in `.env`
- Whitelist your IP in MongoDB Atlas Network Access

**JWT 401 errors**
- Clear localStorage in browser dev tools
- Login again

**Charts not rendering**
- Ensure `ng2-charts` and `chart.js` are installed
- Check browser console for errors

---

## 📝 Notes

- All Angular components use NgModule (no standalone components)
- API URL is configured in `frontend/src/environments/environment.ts`
- Change `apiUrl` to your deployed backend URL for production
"# APEX-GP-F1-Analytics-Platform" 
