# 💰 BudgetWise — AI-Driven Finance Tracker

<div align="center">

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini%20AI-API-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

**A full-stack personal finance management platform powered by Google Gemini AI**

[Features](#-features) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [Screenshots](#-screenshots) · [API Endpoints](#-api-endpoints) · [Contributing](#-contributing)

</div>

---

## 📖 About

**BudgetWise** is an intelligent personal finance tracker that helps users manage their income, expenses, budgets, and savings goals with AI-powered insights. It features a modern dark-themed UI with 3D animations, interactive charts, an AI chatbot financial advisor, community forum, and admin dashboard.

---

## ✨ Features

### 💳 Financial Management
- **Transaction Tracking** — Full CRUD with filtering, sorting, and categorization
- **Budget Planning** — Set monthly budgets per category with visual progress tracking
- **Savings Goals** — Create goals, track contributions, and monitor progress
- **Dashboard** — Real-time financial overview with charts and quick stats

### 🤖 AI-Powered Features (Google Gemini)
- **AI Chatbot** — Context-aware financial assistant on Reports, Budget & Savings pages
- **Monthly Insights** — AI-generated spending pattern analysis
- **Expense Forecast** — Predicted next-month expenses using linear regression + AI
- **Personalized Tips** — Smart saving recommendations based on your data
- **Spending Breakdown** — AI-analyzed category-wise spending reports

### 📊 Reports & Analytics
- **Interactive Charts** — Line, Bar, Pie, and Area charts (Recharts)
- **Expense Prediction Chart** — ML-style trend visualization
- **CSV Export** — Download transactions as Excel-compatible CSV
- **PDF Export** — Formatted financial reports using iText7

### 👥 Community Forum
- **Posts** — Create, view, like, and delete discussion posts
- **Comments** — Engage with the community through comments
- **Likes** — Like/unlike posts with real-time count updates

### 🛡️ Admin Portal
- **Dashboard** — System overview (total users, transactions, categories)
- **User Management** — View all users, inspect their transactions
- **Delete Users** — Cascade delete with confirmation dialog
- **Category Analytics** — Cross-platform category usage stats

### 🔐 Authentication & Security
- **JWT Authentication** — Secure token-based auth
- **Email Verification** — OTP-based email verification via Brevo SMTP
- **Password Reset** — Forgot password flow with OTP
- **Role-Based Access** — USER and ADMIN roles with route protection

### 🎨 UI/UX
- **Dark Theme** — Sleek dark gradient design with cyan accents
- **3D Animations** — Interactive Spline 3D background on landing page
- **Framer Motion** — Smooth page transitions and micro-animations
- **Responsive Design** — Mobile, tablet, and desktop breakpoints
- **Glassmorphism** — Modern semi-transparent card effects

---

## 🛠️ Tech Stack

### Backend
| Technology | Purpose |
|-----------|---------|
| **Java 21** | Runtime |
| **Spring Boot 3.2.5** | Framework |
| **Spring Security** | Authentication & Authorization |
| **Spring Data JPA** | ORM & Database Access |
| **MySQL** | Relational Database |
| **JWT (JJWT 0.11.5)** | Token Authentication |
| **Google Gemini API** | AI Features |
| **iText 7** | PDF Generation |
| **Apache Commons CSV** | CSV Export |
| **Spring Mail + Brevo** | Email/OTP Service |

### Frontend
| Technology | Purpose |
|-----------|---------|
| **React 19** | UI Framework |
| **TypeScript 5.9** | Type Safety |
| **Vite 7** | Build Tool |
| **React Router DOM 7** | Routing |
| **Axios** | HTTP Client |
| **Recharts 3.3** | Charts & Graphs |
| **Framer Motion 12** | Animations |
| **Spline React** | 3D Backgrounds |
| **CSS Modules** | Scoped Styling |

---

## 🚀 Getting Started

### Prerequisites

- **Java 21** (JDK)
- **Node.js 18+** and **npm**
- **MySQL 8.0+**
- **Google Gemini API Key** ([Get one here](https://aistudio.google.com/app/apikey))
- **Brevo SMTP Account** ([Sign up here](https://www.brevo.com/)) — for email OTP

### 1. Clone the Repository

```bash
git clone https://github.com/mdhussain17/AI-Driven-finance-Tracker.git
cd AI-Driven-finance-Tracker
```

### 2. Setup MySQL Database

```sql
CREATE DATABASE budgetwise_db;
```

### 3. Configure Backend

Edit `backend/backend/src/main/resources/application.properties`:

```properties
# MySQL Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/budgetwise_db?useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

# JWT Secret (use a strong random key)
jwt.secret=YOUR_JWT_SECRET_KEY

# Email Configuration (Brevo SMTP)
spring.mail.host=smtp-relay.brevo.com
spring.mail.port=587
spring.mail.username=YOUR_BREVO_USERNAME
spring.mail.password=YOUR_BREVO_PASSWORD

# Gemini AI API
gemini.api.key=YOUR_GEMINI_API_KEY
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent
```

### 4. Run Backend

```bash
cd backend/backend
./mvnw spring-boot:run
```

Backend starts on **http://localhost:8081**

### 5. Run Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend starts on **http://localhost:5173**

### 6. Create Admin User (Optional)

After signing up, promote a user to admin via MySQL:

```sql
UPDATE users SET role = 'ADMIN' WHERE email = 'your-email@example.com';
```

---

## 📁 Project Structure

```
AI-Driven-finance-Tracker/
├── backend/backend/                     # Spring Boot Application
│   ├── src/main/java/com/budgetwise/backend/
│   │   ├── controller/                  # REST Controllers (8)
│   │   ├── service/                     # Business Logic (Interfaces + Impl)
│   │   ├── repository/                  # JPA Repositories
│   │   ├── entity/                      # Database Entities
│   │   ├── dto/                         # Data Transfer Objects
│   │   ├── security/                    # JWT Auth, Filters, CORS
│   │   ├── ai/                          # Gemini AI + Linear Regression
│   │   ├── forum/                       # Forum Feature (Controller, Entity, Repo)
│   │   └── exception/                   # Custom Exceptions
│   └── src/main/resources/
│       └── application.properties       # App Configuration
│
├── frontend/                            # React + TypeScript + Vite
│   ├── src/
│   │   ├── components/                  # Reusable Components
│   │   │   ├── Navbar.tsx               # Navigation Bar
│   │   │   ├── ChatBot.tsx              # AI Chatbot Widget
│   │   │   ├── SplineViewer.tsx         # 3D Background
│   │   │   └── ExpensePredictionChart.tsx
│   │   ├── pages/                       # 15 Page Components
│   │   │   ├── DashboardPage.tsx        # Main Dashboard
│   │   │   ├── TransactionsPage.tsx     # Transaction Management
│   │   │   ├── BudgetPage.tsx           # Budget Planning
│   │   │   ├── SavingsGoalsPage.tsx     # Savings Goals
│   │   │   ├── ReportsPage.tsx          # Reports & Analytics
│   │   │   ├── AdminDashboardPage.tsx   # Admin Portal
│   │   │   ├── ForumPage.tsx            # Community Forum
│   │   │   └── ...                      # Auth pages, Profile, etc.
│   │   ├── services/                    # API Service Layer (8 files)
│   │   ├── utils/                       # Auth Utilities
│   │   └── config/                      # Spline 3D Config
│   └── package.json
│
└── README.md
```

---

## 🔗 API Endpoints

### Authentication (`/api/auth`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/signup` | Register + send OTP |
| POST | `/verify-otp` | Verify email OTP |
| POST | `/signin` | Login → JWT token |
| POST | `/forgot-password` | Send reset OTP |
| POST | `/reset-password` | Reset password |

### Transactions (`/api/transactions`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List transactions |
| POST | `/` | Create transaction |
| PUT | `/{id}` | Update transaction |
| DELETE | `/{id}` | Delete transaction |
| GET | `/summary` | Financial summary |

### Budgets (`/api/budgets`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List budgets |
| POST | `/` | Create budget |
| PUT | `/{id}` | Update budget |
| DELETE | `/{id}` | Delete budget |
| GET | `/status` | Budget vs actual |

### Savings Goals (`/api/savings-goals`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | List goals |
| POST | `/` | Create goal |
| PUT | `/{id}` | Update goal |
| DELETE | `/{id}` | Delete goal |
| POST | `/{id}/contribute` | Add contribution |

### AI (`/api/ai`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/insights` | AI monthly insights |
| GET | `/forecast` | Expense forecast |
| POST | `/chat` | Chat with AI |
| GET | `/spending-breakdown` | Category analysis |
| GET | `/saving-tips/{goalId}` | Goal-specific tips |
| GET | `/personalized-insights` | Custom advice |

### Forum (`/api/forum`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/posts` | All posts |
| POST | `/posts` | Create post |
| POST | `/posts/{id}/like` | Toggle like |
| POST | `/posts/{id}/comments` | Add comment |
| DELETE | `/posts/{id}` | Delete post |

### Admin (`/api/admin`) — *Admin only*
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/summary` | System overview |
| GET | `/users` | All users |
| DELETE | `/users/{id}` | Delete user |

### Export (`/api/reports/export`)
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/csv?startDate=&endDate=` | Download CSV |
| GET | `/pdf?startDate=&endDate=` | Download PDF |

---

## 🗄️ Database Schema

```
┌──────────┐     ┌──────────────┐     ┌─────────────┐
│  USERS   │────<│ TRANSACTIONS │     │   BUDGETS   │
│          │────<│              │     │             │
│ id       │     │ id           │     │ id          │
│ name     │     │ name         │     │ category    │
│ email    │     │ type         │     │ budgetLimit │
│ password │     │ category     │     │ month/year  │
│ role     │     │ amount       │     │ user_id FK  │
│ verified │     │ date         │     └─────────────┘
│ otp      │     │ user_id FK   │
└──────────┘     └──────────────┘     ┌───────────────┐
     │                                │ SAVINGS_GOALS │
     │────<───────────────────────────│               │
     │                                │ id            │
     │     ┌──────────────┐           │ goalName      │
     │────<│ FORUM_POSTS  │           │ targetAmount  │
     │     │              │           │ currentAmount │
     │     │ id           │           │ deadline      │
     │     │ title        │           │ user_id FK    │
     │     │ content      │           └───────────────┘
     │     │ createdAt    │
     │     │ user_id FK   │
     │     └──────┬───────┘
     │            │
     │     ┌──────┴───────┐     ┌─────────────┐
     │────<│FORUM_COMMENTS│     │ FORUM_LIKES │
           │              │     │             │
           │ id           │     │ id          │
           │ content      │     │ user_id FK  │
           │ user_id FK   │     │ post_id FK  │
           │ post_id FK   │     └─────────────┘
           └──────────────┘
```

---

## 📸 Screenshots

> *Coming soon — Add screenshots of your app here!*

<!--
![Dashboard](screenshots/dashboard.png)
![AI Chatbot](screenshots/chatbot.png)
![Reports](screenshots/reports.png)
![Forum](screenshots/forum.png)
-->

---

## 🤝 Contributing

Contributions are welcome! Here's how:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👨‍💻 Author

**Mohammed Hussain**
- GitHub: [@mdhussain17](https://github.com/mdhussain17)

---

<div align="center">

**⭐ Star this repo if you found it helpful!**

Built with ❤️ using Spring Boot, React & Google Gemini AI

</div>
