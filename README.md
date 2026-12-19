# First Step Journey's Official Website

The official website of **First Step Journey (FSJ)**, serving as a digital platform to introduce the organization, showcase its programs and events, and connect with its community.

This repository contains the frontend and backend source code of the FSJ website. It is developed and maintained collaboratively by the FSJ Website Development Team.

## Overview

The website provides information and access to various aspects of First Step Journey, including:

- **Home** — Main landing page introducing First Step Journey.
- **About Us** — Information about the organization.
- **Events** — Pages featuring FSJ programs and events, including Charity, Career Summit, Step Up, Step Talk, and Bootcamp.
- **Community** — Community stories, activities, gallery, and partnerships.
- **Contact** — Contact information and inquiry form.
- **Products** (Soon)

## Tech Stack

### Frontend
- React 19
- JavaScript (ES6+)
- Vite 8
- React Router DOM 7
- CSS
- Lucide React
- Font Awesome

### Backend
- Node.js
- Express.js 5
- Nodemailer
- Multer
- CORS
- dotenv

### Deployment & Development Tools
- Vercel
- Git & GitHub
- npm

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js (20.19+ or 22.12+)
- npm
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
cd website-fsj
```

### 2. Install Frontend Dependencies

```bash
cd frontend
npm install
```

### 3. Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend/` directory.

```env
PORT=5000

FRONTEND_ORIGIN=http://localhost:5173

SMTP_HOST=
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=
SMTP_PASS=

CONTACT_RECEIVER=
```

Fill in the SMTP configuration with the appropriate email service credentials.

**Important:** Never commit `.env` files or expose credentials in the repository.

### 5. Run the Development Servers

**Frontend:**

```bash
cd frontend
npm run dev
```

**Backend:**

```bash
cd backend
npm run dev
```

The frontend will run at:

```text
http://localhost:5173
```

The backend will run at:

```text
http://localhost:5000
```

## Available Scripts

### Frontend

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the production application |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint checks |

### Backend

| Command | Description |
|---|---|
| `npm run dev` | Start the server with Nodemon |
| `npm start` | Start the production server |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Check backend server status |
| POST | `/api/contact` | Submit a contact message |

The contact API supports email delivery through Nodemailer and optional document attachments through Multer.

## Deployment

The project includes a Vercel configuration for deploying the frontend and backend as separate services.

- Frontend: Vite
- Backend: Express

API requests under `/api/*` are routed to the backend service, while other requests are routed to the frontend service.

## Development & Contribution

This project is maintained collaboratively by the First Step Journey Website Development Team.

Contributors are encouraged to:

- Follow the existing project structure and coding conventions.
- Use descriptive commit messages.
- Create separate branches for new features and fixes.
- Test changes before submitting them.
- Submit changes through Pull Requests.
- Keep documentation updated as the project evolves.

## Team

**First Step Journey — Website Team**

---

*Every journey begins with a first step.*
