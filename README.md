# 🚀 ClgOS — AI-Powered Academic Operating System

> A full-stack academic platform that brings student academics, campus resources, productivity, career development, projects, events, and AI-powered learning into one unified system.

---

## 📌 About ClgOS

**ClgOS** is a full-stack web application designed to provide students with a centralized digital platform for managing their academic and campus experience.

The system combines academic management, attendance tracking, internal marks, timetable management, campus information, events, projects, career resources, notifications, analytics, and an AI-powered StudyHub.

The application is built with a modern **React + Vite frontend** and **Django + Django REST Framework backend**.

---

## ✨ Features

### 🎓 Academic Management

* 📊 Student academic dashboard
* 📅 Timetable management
* 📈 Attendance tracking
* 📝 Internal marks management
* 📚 Subject and semester information
* 📆 Academic calendar
* 📊 Academic performance insights

### 🤖 AI StudyHub

* 🧠 AI-assisted learning
* 📄 PDF/document processing
* 🔎 Intelligent study resource discovery
* 💬 AI academic chat
* 📺 YouTube-based learning resources
* 🧩 Retrieval-Augmented Generation (RAG)
* 🤖 Gemini / OpenAI integration

### 🏫 Campus

* 🏢 Campus facilities
* 👨‍🏫 Faculty directory
* 🏛️ Departments
* 🎓 Clubs
* 📍 Campus locations
* 🏛️ Governance information

### 📅 Events & Notifications

* 🎉 College events
* 🖼️ Event galleries
* 🔔 Notifications
* 📢 Notices and announcements
* 📌 Event registration

### 💼 Projects & Career

* 💻 Student project management
* 👥 Project groups
* 🤝 Find project members
* 📤 Project submission
* 💼 Career resources

### 👤 Authentication

* 🔐 User authentication
* 🎫 JWT-based authentication
* 👨‍🎓 Student accounts
* 🛡️ Protected routes
* 👤 Profile management
* 🔑 Password management

### 📊 Analytics

* 📈 Academic analytics
* 📊 Attendance insights
* 📉 Performance tracking
* 📋 Student statistics

---

# 🏗️ Architecture

```text
                         ┌─────────────────────┐
                         │      React + Vite    │
                         │      Frontend        │
                         └──────────┬──────────┘
                                    │
                              REST API / JWT
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ Django REST API     │
                         │ Backend              │
                         └──────────┬──────────┘
                                    │
                ┌───────────────────┼───────────────────┐
                │                   │                   │
                ▼                   ▼                   ▼
        ┌─────────────┐      ┌─────────────┐     ┌──────────────┐
        │   SQLite    │      │  ChromaDB   │     │ AI Services  │
        │  Database   │      │ Vector DB   │     │ Gemini/OpenAI│
        └─────────────┘      └─────────────┘     └──────────────┘
```

---

# 🛠️ Technology Stack

## Frontend

| Technology      | Purpose                   |
| --------------- | ------------------------- |
| React           | User interface            |
| Vite            | Development/build tooling |
| JavaScript      | Application logic         |
| React Router    | Client-side routing       |
| Axios           | API communication         |
| Bootstrap       | UI components             |
| Bootstrap Icons | Icons                     |
| Recharts        | Data visualization        |

## Backend

| Technology            | Purpose                   |
| --------------------- | ------------------------- |
| Python                | Backend language          |
| Django                | Web framework             |
| Django REST Framework | REST APIs                 |
| Simple JWT            | Authentication            |
| SQLite                | Development database      |
| python-dotenv         | Environment configuration |

## AI & Data Processing

| Technology    | Purpose             |
| ------------- | ------------------- |
| Google Gemini | AI capabilities     |
| OpenAI        | AI integration      |
| ChromaDB      | Vector storage      |
| PyMuPDF       | PDF processing      |
| pdfplumber    | PDF text extraction |

---

# 📁 Project Structure

```text
ClgOS/
│
├── Backend/
│   ├── academics/
│   ├── accounts/
│   ├── analytics/
│   ├── campus/
│   ├── career/
│   ├── clgos/
│   ├── core/
│   ├── dashboard/
│   ├── events/
│   ├── projects/
│   ├── public/
│   ├── studyhub/
│   ├── templates/
│   ├── static/
│   ├── manage.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── docs/
│
├── .gitignore
├── README.md
└── ClgOS_Presentation_Content.md
```

---

# 🚀 Getting Started

## Prerequisites

Make sure you have installed:

* Python 3.10+
* Node.js 18+
* npm
* Git

---

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/ClgOS.git
cd ClgOS
```

---

# ⚙️ Backend Setup

Open a terminal and navigate to:

```bash
cd Backend
```

### Create a virtual environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

---

# 🔐 Environment Variables

Create a `.env` file inside the `Backend` directory.

Use:

```text
Backend/.env.example
```

as your template.

Example:

```env
DJANGO_SECRET_KEY=your-secret-key

GOOGLE_API_KEY=your-google-api-key
OPENAI_API_KEY=

EMAIL_HOST_USER=your-email@example.com
EMAIL_HOST_PASSWORD=your-email-app-password
```

> ⚠️ Never commit your `.env` file to GitHub.

---

# 🗄️ Database Setup

From the `Backend` directory:

```bash
python manage.py migrate
```

Create an administrator account:

```bash
python manage.py createsuperuser
```

---

# ▶️ Start Backend

```bash
python manage.py runserver
```

Backend:

```text
http://127.0.0.1:8000/
```

---

# 💻 Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173/
```

---

# 🧪 Useful Commands

## Backend

Run development server:

```bash
python manage.py runserver
```

Check Django configuration:

```bash
python manage.py check
```

Create migrations:

```bash
python manage.py makemigrations
```

Apply migrations:

```bash
python manage.py migrate
```

Run tests:

```bash
python manage.py test
```

---

## Frontend

Start development server:

```bash
npm run dev
```

Build production version:

```bash
npm run build
```

Run linting:

```bash
npm run lint
```

Preview production build:

```bash
npm run preview
```

---

# 🔒 Security

Sensitive configuration is intentionally excluded from the repository.

The following should never be committed:

```text
.env
API keys
Passwords
Django production SECRET_KEY
Local databases
ChromaDB data
Virtual environments
node_modules
```

The repository provides:

```text
.env.example
```

as a safe configuration template.

---

# 🗺️ Roadmap

* [ ] Production deployment
* [ ] PostgreSQL integration
* [ ] Advanced AI tutoring
* [ ] Personalized study plans
* [ ] Real-time notifications
* [ ] Advanced academic analytics
* [ ] Mobile application
* [ ] Automated testing
* [ ] CI/CD pipeline
* [ ] Production monitoring

---

# 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature
```

3. Make your changes.
4. Commit your changes.

```bash
git add .
git commit -m "feat: add your feature"
```

5. Push the branch.

```bash
git push origin feature/your-feature
```

6. Open a Pull Request.

---

# 📄 License

This project is currently intended for academic and educational purposes.

---

# 👨‍💻 Project

**ClgOS — AI-Powered Academic Operating System**

A full-stack academic technology platform combining:

**React + Django + REST APIs + AI + RAG + Academic Analytics**

Built as a college project with the goal of creating a unified digital academic experience.
