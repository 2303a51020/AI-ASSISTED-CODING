# 🛡️ HireSight – Job Scam Detection Platform

HireSight is a full-stack web application that helps job seekers identify and report fraudulent job listings. It provides a dashboard for tracking analysed jobs, a community-driven report system, and an admin panel for platform moderation.

---

## 🚀 Features

- 🔐 **User Authentication** — Secure sign up, login, and session management
- 📊 **Dashboard** — Overview of analysed jobs and recent activity
- 🔍 **Job Scam Analysis** — Submit job listings for scam detection
- 🚩 **Report System** — Community reporting of suspicious job postings
- 👤 **User Profiles** — Manage account info and upload a profile picture
- 🛠️ **Admin Panel** — Moderate users, jobs, and reports
- ⚡ **Flash Notifications** — Real-time success and error feedback
- 🗄️ **Session Persistence** — Sessions stored in MongoDB via `connect-mongo`

---

## 🧰 Tech Stack

| Layer        | Technology                          |
|--------------|-------------------------------------|
| Runtime      | Node.js                             |
| Framework    | Express.js                          |
| View Engine  | EJS (Embedded JavaScript Templates) |
| Database     | MongoDB + Mongoose ODM              |
| Auth         | bcryptjs + express-session          |
| File Uploads | Multer                              |
| Dev Tool     | Nodemon                             |

---

## 📁 Project Structure

```
HireSight/
├── app.js                  # App entry point
├── config/
│   └── db.js               # MongoDB connection
├── controllers/
│   ├── authController.js
│   ├── dashboardController.js
│   ├── jobController.js
│   ├── profileController.js
│   ├── reportController.js
│   └── adminController.js
├── middleware/
│   ├── auth.js             # Auth guard middleware
│   └── upload.js           # Multer file upload config
├── models/
│   ├── User.js
│   ├── Job.js
│   └── Report.js
├── routes/
│   ├── auth.js
│   ├── dashboard.js
│   ├── jobs.js
│   ├── reports.js
│   ├── profile.js
│   └── admin.js
├── views/
│   ├── layouts/
│   ├── partials/
│   ├── auth/
│   ├── dashboard/
│   ├── jobs/
│   ├── reports/
│   ├── profile/
│   ├── admin/
│   └── error.ejs
├── public/                 # Static assets (CSS, JS, images)
├── .env.example            # Environment variable template
├── .gitignore
└── package.json
```

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [MongoDB](https://www.mongodb.com/) (local or Atlas)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/hiresight.git
   cd hiresight
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**

   Copy the example env file and fill in your values:
   ```bash
   cp .env.example .env
   ```

   `.env` variables:
   ```env
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/hiresight
   SESSION_SECRET=your_super_secret_session_key_change_this_in_production
   NODE_ENV=development
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser** and navigate to:
   ```
   http://localhost:3000
   ```

---

## 📜 Available Scripts

| Script        | Command          | Description                        |
|---------------|------------------|------------------------------------|
| Start         | `npm start`      | Run the app with Node.js           |
| Development   | `npm run dev`    | Run with Nodemon (auto-restart)    |

---

## 🔌 API Routes Overview

| Method | Route              | Description                      | Auth Required |
|--------|--------------------|----------------------------------|---------------|
| GET    | `/`                | Landing / Login page             | No            |
| POST   | `/login`           | Authenticate user                | No            |
| POST   | `/register`        | Register a new user              | No            |
| GET    | `/logout`          | Logout session                   | Yes           |
| GET    | `/dashboard`       | User dashboard                   | Yes           |
| GET    | `/jobs`            | Browse / submit job listings     | Yes           |
| GET    | `/reports`         | View & submit reports            | Yes           |
| GET    | `/profile`         | View user profile                | Yes           |
| GET    | `/admin`           | Admin panel                      | Admin only    |

---

## 🔒 Security Notes

- Passwords are hashed using **bcryptjs** before being stored
- Sessions are stored server-side in MongoDB to prevent tampering
- Always change `SESSION_SECRET` to a strong, random value in production
- Never commit your `.env` file — it is listed in `.gitignore`

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> Built with ❤️ to make the job market safer for everyone.
