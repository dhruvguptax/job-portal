# 💼 Job Portal — Full-Stack MERN Application

> A full-stack job portal web application created by **Dhruv Gupta**, built with the **MERN stack** (MongoDB, Express.js, React, Node.js) to connect job seekers (students) and recruiters on a unified, responsive platform.

---

## 📖 Overview

Designed and developed as a complete end-to-end full-stack project by **Dhruv Gupta**, this application provides role-based workflows for both candidates and recruiters. Job seekers can discover opportunities, manage their profiles and resumes, and track application statuses, while recruiters can register companies, publish job openings, and review applicants from a dedicated dashboard.

---

## ✨ Key Features

### 🔐 Authentication & Role-Based Access
- Secure user registration and login powered by **JWT** (stored in HTTP-only cookies) and **bcryptjs** password hashing
- Distinct experiences and protected routes for **Students** and **Recruiters**

### 🎓 For Job Seekers (Students)
- Browse, search, and filter available job listings
- View detailed job descriptions and company information
- Apply to jobs and track real-time application status
- Update profile details, skills, and resume uploads via **Cloudinary**

### 🧑‍💼 For Recruiters
- Register and manage company profiles
- Create, edit, and manage job postings
- Review applicants per job posting and update application statuses

### 🎨 UI & Experience
- Responsive, modern interface built with **React 19**, **Tailwind CSS v4**, and **shadcn/ui** (Radix UI)
- Smooth animations and transitions with **Framer Motion**
- Persistent client-side state management using **Redux Toolkit** and **Redux Persist**
- Toast notifications powered by **Sonner**

---

## 🛠️ Tech Stack

### Frontend (`Client/`)
- **React 19** & **Vite** — Fast component-based UI and build tooling
- **Tailwind CSS v4** & **shadcn/ui** — Utility-first styling and accessible UI primitives
- **Framer Motion** — Interactive animations and transitions
- **Redux Toolkit** & **Redux Persist** — Global and persisted state management
- **React Router DOM** — Client-side routing
- **Axios** — HTTP client for REST API communication

### Backend (`Server/`)
- **Node.js** & **Express.js** — RESTful API server
- **MongoDB** & **Mongoose** — NoSQL database and schema modeling
- **JWT (`jsonwebtoken`)** & **cookie-parser** — Cookie-based authentication
- **bcryptjs** — Password hashing
- **Multer**, **Datauri**, & **Cloudinary** — File handling and cloud media storage

---

## 📁 Project Structure

```text
job-portal/
├── Client/                 # React + Vite frontend
│   ├── public/             # Static assets
│   └── src/
│       ├── assets/         # Images and static resources
│       ├── components/     # Reusable UI and page components
│       ├── hooks/          # Custom React hooks
│       ├── lib/            # Utility helpers
│       ├── redux/          # Redux store and slices
│       └── utils/          # API constants and helpers
├── Server/                 # Node.js + Express backend
│   ├── controllers/        # Route handler logic
│   ├── middlewares/        # Auth (JWT) and Multer file upload middlewares
│   ├── models/             # Mongoose schemas (User, Company, Job, Application)
│   ├── routes/             # Express API routes
│   ├── utils/              # Database connection, Cloudinary, and DataURI helpers
│   └── index.js            # Server entry point
└── README.md
```

---

## 🔌 API Endpoints

All backend routes are mounted under `/api/v1`:

| Resource | Base Path |
| :--- | :--- |
| Users | `/api/v1/user` |
| Companies | `/api/v1/company` |
| Jobs | `/api/v1/job` |
| Applications | `/api/v1/application` |

---

## ⚙️ Getting Started

### 1. Prerequisites
- **Node.js** (v18+ recommended)
- **MongoDB** (local instance or MongoDB Atlas)
- **Cloudinary** account for file/image uploads

### 2. Configure Environment Variables

Create a `.env` file inside the `Server/` directory:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=8000
SECRET_KEY=your_jwt_secret_key

CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

FRONTEND_URL=http://localhost:5173
```

### 3. Install Dependencies

```bash
# Install backend dependencies
cd Server
npm install

# Install frontend dependencies
cd ../Client
npm install
```

### 4. Run the Application

Open two terminal windows:

```bash
# Terminal 1 — Start the Express backend (with nodemon)
cd Server
npm run dev
```

```bash
# Terminal 2 — Start the Vite React frontend
cd Client
npm run dev
```

### 5. Access Locally
- **Frontend:** `http://localhost:5173`
- **Backend API:** `http://localhost:8000` (or `3000` if `PORT` is unset)

---

## 👨‍💻 Author

**Dhruv Gupta**
- Full-Stack Developer — Creator & Maintainer of this project

---

## 📜 License

This project is open-source and available for learning and portfolio use.
