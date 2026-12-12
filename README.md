<p align="center">
  <h1 align="center">🏙️ CivicFlow — Smart Issue Reporting System</h1>
  <p align="center">
    A transparent, full-stack civic platform connecting citizens with city authorities. Report, track, and resolve neighborhood issues — together.
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React 19"/>
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js Express"/>
  <img src="https://img.shields.io/badge/MongoDB-Mongoose-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB Mongoose"/>
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT Auth"/>
  <img src="https://img.shields.io/badge/License-ISC-blue?style=for-the-badge" alt="License ISC"/>
</p>

---

<p align="center">
  <b>🚀 Live Demo</b> · <b>📖 API Docs</b> · <b>🐛 Report Bug</b> · <b>✨ Request Feature</b>
</p>

---

## 🎯 The Problem

Potholes. Broken streetlights. Overflowing trash bins. Traffic hazards.  
Citizens see these every day — but reporting them is often a maze of phone calls, emails, and silence.

**CivicFlow** flips the script. One platform where residents report issues instantly, authorities act transparently, and every report gets tracked from submission to resolution.

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔐 **Auth & Roles** | Secure JWT-based login/signup with `user` and `admin` roles |
| 📝 **Smart Issue Reporting** | Report civic issues with title, description, category, and location |
| 🎯 **Auto-Priority Detection** | Keywords like "urgent" or long descriptions automatically bump priority |
| 📊 **Status Lifecycle** | Track issues through `submitted → in_progress → resolved` |
| 🛠️ **Admin Dashboard** | Analytics with resolution rates and issue counts (Chart.js powered) |
| 🔍 **Search & Filter** | Find issues by keyword and status in real time |
| ⚡ **Rate Limiting & Helmet** | Production-grade backend security out of the box |
| 📱 **Responsive UI** | Clean, modern interface built with React + Vite |

---

## 🗂️ Project Structure

```
smart-issue-system/
├── backend/                    # Node.js + Express API
│   ├── config/
│   │   └── db.js               # MongoDB connection
│   ├── controllers/            # (route logic)
│   ├── middleware/
│   │   ├── auth.js             # JWT verification
│   │   └── role.js             # Role-based access control
│   ├── models/
│   │   ├── User.js             # Users (user / admin)
│   │   ├── Issue.js            # Civic issues
│   │   └── StatusLog.js        # Status change history
│   ├── routes/
│   │   ├── auth.js             # /api/auth (register, login)
│   │   ├── issues.js           # /api/issues (CRUD, status, priority)
│   │   └── admin.js            # /api/admin (analytics)
│   ├── server.js               # Entry point
│   ├── .env.example            # Backend env template
│   └── package.json
├── Root/
│   └── frontend/               # React + Vite SPA
│       ├── src/
│       │   ├── App.jsx         # Router + views (Landing, Dashboard, Auth)
│       │   ├── App.css         # Styles
│       │   └── main.jsx
│       ├── .env.example        # Frontend env template
│       └── package.json
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

**Backend**
- [Node.js](https://nodejs.org/) · [Express](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/) + [Mongoose](https://mongoosejs.com/)
- [JWT](https://jwt.io/) + [bcrypt](https://github.com/kelemana/node.bcrypt.js/)
- [Helmet](https://helmetjs.github.io/) · [CORS](https://github.com/expressjs/cors) · [express-rate-limit](https://github.com/nfriedly/express-rate-limit)
- [multer](https://github.com/expressjs/multer) (file uploads ready)

**Frontend**
- [React 19](https://react.dev/) · [Vite](https://vite.dev/)
- [React Router DOM](https://reactrouter.com/)
- [Axios](https://axios-http.com/)
- [Chart.js](https://www.chartjs.org/) + [react-chartjs-2](https://github.com/reactchartjs/react-chartjs-2)

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- MongoDB (Atlas or local)
- npm / yarn

### 1️⃣ Clone the repo

```bash
git clone https://github.com/Neer0701/smart-issue-reporting-system.git
cd smart-issue-system
```

### 2️⃣ Backend setup

```bash
cd backend
cp .env.example .env
# edit .env with your MONGO_URI and JWT_SECRET

npm install
npm start          # runs on http://localhost:5000
```

### 3️⃣ Frontend setup

```bash
cd Root/frontend
cp .env.example .env
# verify VITE_API_URL points to your backend

npm install
npm run dev        # runs on http://localhost:5173
```

### 4️⃣ Seed an admin (optional)

Register a user via `/api/auth/register`, then manually set `role: "admin"` in MongoDB for that user to unlock the analytics panel.

---

## 📡 API Reference

### Auth
| Method | Endpoint | Body | Access |
|--------|----------|------|--------|
| POST | `/api/auth/register` | `{ name, email, password }` | Public |
| POST | `/api/auth/login` | `{ email, password }` | Public |

### Issues
| Method | Endpoint | Body | Access |
|--------|----------|------|--------|
| POST | `/api/issues` | `{ title, description, category, location }` | Auth |
| GET | `/api/issues` | — | Auth (users see own; admins see all) |
| PUT | `/api/issues/:id/status` | `{ status }` | Auth |
| PUT | `/api/issues/:id/priority` | `{ priority }` | Admin only |

### Admin
| Method | Endpoint | Body | Access |
|--------|----------|------|--------|
| GET | `/api/admin/analytics` | — | Admin only |

*All protected routes require `Authorization: Bearer <token>`.*

---

## 📸 Screenshots

> Add screenshots here to showcase the landing page, dashboard, and admin analytics.

```markdown
<!-- Example -->
![Landing Page](./screenshots/landing.png)
![Dashboard](./screenshots/dashboard.png)
![Analytics](./screenshots/analytics.png)
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to open issues and pull requests.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the ISC License. See `LICENSE` for more information.

---

<p align="center">
  <b>Built with ❤️ for smarter cities.</b> <br>
  <i>CivicFlow — Report. Track. Resolve.</i>
</p>
