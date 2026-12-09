# CleverPrep

**AI-Powered Personalized Learning & Exam Preparation Platform**

CleverPrep transforms static academic PDFs and lecture notes into active study workspaces: active-recall flashcards, 4-option practice quizzes, conversational document Q&A tutoring, Focus Sessions, and dual-speaker audio podcasts.

---

## 1. Deployment Status

- **Live Application URL (Frontend):** [https://cleverprep-t9r6.onrender.com/](https://cleverprep-t9r6.onrender.com/)
- **Backend Health Check:** [https://cleverprep-backend.onrender.com/api/test](https://cleverprep-backend.onrender.com/api/test) (Live)
- **Local Health Check:** `http://localhost:5050/api/test`
- **Repository URL:** [https://github.com/varunee-it/CleverPrepp.git](https://github.com/varunee-it/CleverPrepp.git)

---

## 2. Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for Docker setup) **or** Node.js 20+ (for local Node setup).
- A MongoDB connection string (local MongoDB instance or [MongoDB Atlas](https://www.mongodb.com/atlas)).
- A [Google Gemini API Key](https://aistudio.google.com/) (required at backend startup).

---

## 3. Quick Start — Local Setup (Docker Compose, 3 Commands)

> [!IMPORTANT]
> **`backend/.env` must exist before running `docker compose up --build`.**
> [docker-compose.yml](docker-compose.yml) mounts `./backend/.env` via `env_file`, and the backend exits on startup if `GEMINI_API_KEY` is missing. There is no `.env.example` template in the repository, so create `backend/.env` using Section 4 before Step 3 below.

```bash
# 1. Clone repository
git clone https://github.com/varunee-it/CleverPrepp.git

# 2. Enter project directory (create backend/.env here before starting)
cd CleverPrepp

# 3. Build and run all services (after creating backend/.env)
docker compose up --build
```

### Alternative: Run Locally Without Docker (4 Commands, after creating `backend/.env`)

```bash
npm install --prefix backend
npm install --prefix frontend
npm run dev --prefix backend
npm run dev --prefix frontend
```

### Access Points

- **Frontend Web Application:** [http://localhost:5173](http://localhost:5173)
- **Backend REST API:** [http://localhost:5050](http://localhost:5050)
- **Backend Unit Tests:** `npm test --prefix backend`

---

## 4. Environment Configuration

### Required Backend Variables (`backend/.env`)

Create `backend/.env` before starting the application:

```env
PORT=5050
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/cleverprep?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret_key_here
GEMINI_API_KEY=your_gemini_api_key_here
FRONTEND_URL=http://localhost:5173
CLIENT_URL=http://localhost:5173
```

| Variable         | Required | Default                 | Purpose in Code                                                                                                                                                                            |
| ---------------- | -------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `MONGO_URI`      | **Yes**  | —                       | MongoDB & GridFS connection URI ([backend/config/db.js](backend/config/db.js))                                                                                                             |
| `JWT_SECRET`     | **Yes**  | —                       | Signing and verifying JWT authentication tokens ([backend/controllers/authController.js](backend/controllers/authController.js), [backend/middleware/auth.js](backend/middleware/auth.js)) |
| `GEMINI_API_KEY` | **Yes**  | —                       | Google Gemini API key (`process.exit(1)` if unset at [backend/utils/geminiService.js](backend/utils/geminiService.js))                                                                     |
| `PORT`           | No       | `5050`                  | Express server port ([backend/server.js](backend/server.js))                                                                                                                               |
| `NODE_ENV`       | No       | `development`           | Enables verbose Focus Session sync logs in `development`; set to `production` in `docker-compose.yml`                                                                                      |
| `FRONTEND_URL`   | No       | —                       | Extra frontend origin added to the backend **CORS** whitelist (`http://localhost:5173` and `http://localhost:5174` are allowed by default in [backend/server.js](backend/server.js))       |
| `CLIENT_URL`     | No       | `http://localhost:5173` | Frontend base URL used to build **password-reset email links** ([backend/controllers/authController.js](backend/controllers/authController.js))                                            |

### Optional Backend Feature Variables (`backend/.env`)

| Variable                                                             | Default                                                                 | Purpose                                                                                                                                     |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `JWT_EXPIRES_IN`                                                     | `7d`                                                                    | Token lifetime for issued JWTs                                                                                                              |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM` | `smtp.gmail.com`, `587`, —, —, `"CleverPrep" <no-reply@cleverprep.com>` | SMTP transport for OTP verification and password-reset emails ([backend/utils/sendEmail.js](backend/utils/sendEmail.js))                    |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`                           | —                                                                       | Google OAuth sign-in verification and token exchange ([backend/controllers/authController.js](backend/controllers/authController.js))       |
| `TTS_PROVIDER`                                                       | `edge`                                                                  | Podcast speech synthesis provider (`edge` or `elevenlabs` in [backend/utils/ttsService.js](backend/utils/ttsService.js))                    |
| `ELEVENLABS_API_KEY`                                                 | —                                                                       | Required only if `TTS_PROVIDER=elevenlabs`                                                                                                  |
| `MAX_FILE_SIZE`                                                      | `10485760`                                                              | Maximum PDF upload size in bytes (10 MB) ([backend/config/multer.js](backend/config/multer.js))                                             |
| `MIN_XP_SESSION_MINUTES`                                             | `15`                                                                    | Minimum Focus Session duration (minutes) eligible for XP ([backend/controllers/focusController.js](backend/controllers/focusController.js)) |

### Optional Frontend Variables (`frontend/.env`)

| Variable                | Default                | Purpose                                                                                                     |
| ----------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| `VITE_API_URL`          | `""` (relative `/api`) | Backend API base URL (`""` works with the Nginx `/api/` proxy in Docker and Vite `/api` proxy in local dev) |
| `VITE_GOOGLE_CLIENT_ID` | —                      | Google OAuth Client ID for frontend Sign-In (`LoginPage.jsx` / `RegisterPage.jsx`)                          |

---

## 5. Our Team

**Academic Program:** M.Sc. (IT), Dhirubhai Ambani University  
**Project Guide:** Prof. Ankush Chander

| Enrollment Number | Team Member     |
| ----------------- | --------------- |
| 202512001         | Shruti Makwana  |
| 202512064         | Krisha Shah     |
| 202512067         | Varunee Agrawal |
| 202512085         | Hardi Dhadhal   |
