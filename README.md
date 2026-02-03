# LandInsight Backend 🚀

This is the backend server for LandInsight, built with Node.js, Express, and Prisma.

## 🛠 Tech Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: PostgreSQL (Prisma ORM)
- **AI**: Google Gemini API
- **Auth**: JWT (JSON Web Tokens)

## 🚀 Setup & Installation

### 1. Prerequisites
- Node.js (v18 or higher)
- PostgreSQL installed and running locally

### 2. Configuration
Create a `.env` file in the root directory (copy from `.env.example`):
```env
DATABASE_URL="postgresql://postgres:YOUR_PASSWORD@localhost:5432/landinsight"
GEMINI_API_KEY="your_gemini_api_key"
JWT_SECRET="your_jwt_secret"
PORT=4000
FRONTEND_ORIGIN="http://localhost:3000"
```
**Note:** Replace `YOUR_PASSWORD` with your actual PostgreSQL password.

### 3. Database Initialization
Make sure you have created a database named `landinsight` in your local PostgreSQL. Then run:
```bash
npm install
npx prisma generate
npx prisma db push
```

### 4. Running the Server
```bash
# Development mode
npm run dev

# Production mode
npm run build
npm start
```

## 🔌 API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `POST` | `/api/auth/register` | User registration |
| `POST` | `/api/auth/login` | User login |
| `GET` | `/api/analysis` | Get user's land parcels |
| `POST` | `/api/analysis/analyze` | Analyze a parcel with AI |

---
*"Backend for turning raw spatial data into actionable insights."*
