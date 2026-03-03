# 🎊 Tet Planner

<p align="center">
  <i>Planning, celebrating and making every Tet unforgettable</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

---

### WeCamp Batch 9 - Team Winx

A full-stack web application for planning Vietnamese Lunar New Year (Tet) celebrations. Create Tet plans, organize tasks across timeline phases, track budgets with multi-currency support, manage shopping lists, collaborate with family members, and get AI-powered planning assistance — all with a beautiful, gamified user experience.

**Live Demo**: [Google Drive](https://drive.google.com/file/d/1m6u1vfS1y1r-rhzpsilOf62WAUztFgOd/view?usp=sharing)  
**Frontend Repo**: [tetplanner-fe](./tetplanner-fe)  
**Backend Repo**: [tetplanner-be](./tetplanner-be)

---

## ✨ Features

**🎯 Smart Task Management**
- Timeline views with phase-based planning (Pre-Tet, Tet Eve, Tet Days, Post-Tet)
- Priority levels, status tracking, and deadline management
- Shopping mode with price estimates and purchase tracking
- Subtask support with auto-calculated progress

**💰 Finance Dashboard**
- Real-time budget monitoring and transaction history
- Multi-currency support (VND, USD, etc.)
- Category-wise expense breakdown
- Budget allocation and spending analysis

**👥 Collaboration**
- Invite family members to shared Tet plans
- Role management (OWNER, EDITOR, VIEWER)
- Task assignment and notifications

**🎮 Gamified Experience**
- Interactive UI with falling petals and traditional lanterns
- Custom theming system
- Reward elements to keep users engaged

**🤖 AI Assistant**
- AI-powered planning suggestions using Google Gemini
- Context-aware Tet preparation tips

**📱 Modern UX**
- Responsive design for mobile and desktop
- Calendar integration
- Dark/Light theme switching
- Toast notifications

---

## 🛠 Tech Stack

### Frontend
**Core**: React 18 • TypeScript • Vite  
**State**: Zustand • React Context  
**UI**: TailwindCSS • Shadcn/ui  
**Network**: Axios

### Backend
**Core**: NestJS • TypeScript • TypeORM  
**Database**: PostgreSQL (Supabase)  
**Auth**: Passport JWT • bcrypt  
**Services**: Google Gemini AI • Brevo Email • Supabase Storage  
**Tools**: Swagger • ESLint • Prettier • Jest

### Infrastructure
**Hosting**: Render (free tier)  
**Database**: Supabase (free tier)  
**Storage**: Supabase Storage (S3-compatible)  
**CI/CD**: GitHub Actions

---

## 📂 Repository Structure

```
tet-planner/
├── tetplanner-fe/          # React frontend application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── contexts/       # Global providers (Auth, Theme, Toast)
│   │   ├── hooks/          # Custom React hooks
│   │   ├── pages/          # Route components
│   │   ├── routes/         # Navigation & guards
│   │   ├── services/       # API client layer
│   │   ├── stores/         # Zustand state management
│   │   ├── types/          # TypeScript definitions
│   │   └── utils/          # Helper functions
│   └── README.md
│
└── tetplanner-be/          # NestJS backend API
    ├── src/
    │   ├── auth/           # Authentication module
    │   ├── users/          # User management
    │   ├── tet_configs/    # Tet configuration module
    │   ├── categories/     # Category management
    │   ├── timeline_phases/ # Phase management
    │   ├── todo_items/     # Task management
    │   ├── budget_transactions/ # Finance tracking
    │   ├── collaborators/  # Collaboration system
    │   ├── notifications/  # Notification service
    │   └── ai_chat/        # AI assistant
    └── README.md
```

---

## 🚀 Quick Start

### Prerequisites
- Node.js v18+
- npm or yarn
- PostgreSQL (or Supabase account)

### Frontend Setup

```bash
cd tetplanner-fe
npm install
npm run dev
```

### Backend Setup

```bash
cd tetplanner-be
npm install

# Create .env file (see tetplanner-be/README.md for configuration)
npm run start:dev
```

**API Documentation**: `http://localhost:3001/api/docs`

---

## ⚠️ Known Limitations

**Performance**
- Hosted on free tier (Render + Supabase) → cold starts up to 30-50 seconds
- Shared resources = slower response times
- Not suitable for high-traffic production use

**Testing**
- Test files exist but implementations incomplete
- No E2E or integration test coverage

**Features**
- Email verification works but no resend/expiration
- Notifications require polling (no WebSocket)
- No rate limiting or caching layer
- Collaboration permission enforcement inconsistent

---

## 👥 Team Winx

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/hankhongg">
        <img src="https://github.com/hankhongg.png" width="100px;" alt="Han Khong"/><br />
        <sub><b>Không Huỳnh Ngọc Hân</b></sub>
      </a><br />
      <sub>Backend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/viLam11">
        <img src="https://github.com/viLam11.png" width="100px;" alt="Bao Ngoc"/><br />
        <sub><b>Huỳnh Bảo Ngọc</b></sub>
      </a><br />
      <sub>Frontend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/ynhind">
        <img src="https://github.com/ynhind.png" width="100px;" alt="Yen Nhi"/><br />
        <sub><b>Nguyễn Đức Yến Nhi</b></sub>
      </a><br />
      <sub>Frontend Developer</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://github.com/linhlk123">
        <img src="https://github.com/linhlk123.png" width="100px;" alt="Khanh Linh"/><br />
        <sub><b>Lưu Khánh Linh</b></sub>
      </a><br />
      <sub>Frontend Developer</sub>
    </td>
    <td align="center">
      <a href="https://github.com/lngphgthao">
        <img src="https://github.com/lngphgthao.png" width="100px;" alt="Phuong Thao"/><br />
        <sub><b>Lê Ngọc Phương Thảo</b></sub>
      </a><br />
      <sub>Frontend Developer</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <i>Developed for <b>NAB WeCamp Batch 9</b></i><br>
  Making every Tet celebration unforgettable! 🎊🌸
</p>
