# TeamSync – Team Project Management App

TeamSync is a **full-stack project management application** built with the **MERN stack**.  
It helps teams organize their work by providing features like **secure authentication, workspace management, project tracking, task assignment, analytics dashboards, and role-based access**.  
The app is designed for real-world team collaboration and scalable multi-user environments.

---

## 🚀 Features

- **Authentication**
  - Google Sign-In & Email/Password login
  - Secure cookie-based session management

- **Workspaces**
  - Create and manage multiple workspaces
  - Invite members via email

- **Projects & Epics**
  - Add projects under workspaces
  - Break work into epics for better organization

- **Tasks**
  - Full CRUD support (Create, Read, Update, Delete)
  - Assign tasks to members
  - Task priority and status management

- **Roles & Permissions**
  - Role-based access control (Owner, Admin, Member)
  - Restrict sensitive actions for non-admins

- **Analytics Dashboard**
  - Visualize project and task progress
  - Monitor member performance

- **Filters & Search**
  - Search tasks by status, priority, or assignee

- **Pagination & Load More**
  - Smooth handling of large datasets

- **Database Reliability**
  - Seeding for test data
  - Mongoose transactions for strong data integrity

---

## 🛠️ Tech Stack

**Frontend**

- React.js + TypeScript
- TailwindCSS + Shadcn UI
- Vite.js

**Backend**

- Node.js + Express.js
- MongoDB + Mongoose

**Authentication**

- Google OAuth
- Email/Password

---

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone git remote add origin https://github.com/Suresh-Choudhary15/TeamSync-Team-Project-Management-App.git
cd TeamSync
```

### 2. Backend Setup

```bash
cd backend
npm install
npm run dev
```

### 3.Frontend Setup

```bash
cd client
npm install
npm run dev
```

### 4. Environment Variables

frontend:- .env file:  
VITE_API_BASE_URL="http://localhost:8000/api"

backend:- .env file:
PORT=8000
NODE_ENV=development
MONGO_URI="your_mongo_URI"

JWT_SECRET="Your_secret_key"
JWT_EXPIRES_IN="1d"

SESSION_SECRET="your_session_key"
SESSION_EXPIRES_IN="1d"

GOOGLE_CLIENT_ID="Your_google_client_id"
GOOGLE_CLIENT_SECRET="secret_Client_key"
GOOGLE_CALLBACK_URL=http://localhost:8000/api/auth/google/callback

FRONTEND_ORIGIN="your_frontend_url"
FRONTEND_GOOGLE_CALLBACK_URL="your_frontend_url_google_callback"

✅ Usage

Register/Login with Google or Email/Password.

Create a workspace and invite members.

Add projects and tasks with assignees, priority, and deadlines.

Use filters and search to quickly find tasks.

Track progress on the analytics dashboard.

🔒 Security Considerations

Cookie-based session management

Role-based access control (RBAC)

Mongoose transactions for data consistency

📈 Future Enhancements

File upload support for tasks/projects

Real-time notifications

Mobile app version using React Native

Integration with Slack/Google Calendar

---
