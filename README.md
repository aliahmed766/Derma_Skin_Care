# ✨ Derma Glow

> AI-powered skincare analysis and dermatology clinic management platform.

Derma Glow combines **YOLO-based skin condition detection**, **AI-driven personalized recommendations** (via Groq/OpenAI), and a full-featured **clinic management system** — all wrapped in a modern React dashboard.

---

## 🖼️ Features

- **AI Skin Assessment** — Upload a photo and get instant skin condition detection using a custom-trained YOLOv8 model (`exp-2.pt`)
- **Personalized Recommendations** — GPT-powered skincare advice tailored to detected conditions and local weather data
- **Clinic Explorer** — Browse, search, and view detailed dermatology clinic profiles
- **Appointment Sessions** — Book and manage consultation sessions with clinics
- **Admin Dashboard** — Manage clinics, users, and sessions from a dedicated admin panel
- **Real-time Chat** — Socket.IO-powered messaging between users and clinics
- **Weather-Aware Suggestions** — Integrates OpenWeather / WeatherAPI for environment-based skincare tips
- **Google OAuth** — Seamless sign-in with Google
- **PDF Reports** — Generate and download skin assessment reports via `html2pdf.js`

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, Vite, Redux Toolkit, React Router v6, Tailwind CSS, Lucide Icons, SweetAlert2 |
| **Backend** | Node.js, Express, Mongoose (MongoDB), Passport.js, Socket.IO, Winston Logger |
| **AI / ML** | YOLOv8 (Ultralytics), Groq API (OpenAI-compatible), Python |
| **Auth** | JWT, Google OAuth 2.0, Passport |
| **Email** | Nodemailer (SMTP) |

---

## 📁 Project Structure

```
Derma-Glow/
├── frontend/                # React + Vite client app
│   └── src/
│       ├── components/      # Shared UI (Layout, AdminLayout, WeatherModal, etc.)
│       ├── pages/           # Route pages
│       │   ├── Home/
│       │   ├── Auth/
│       │   ├── Dashboard/
│       │   ├── SkinAssessment/
│       │   ├── ExploreClinics/
│       │   ├── ClinicDetail/
│       │   ├── Chat/
│       │   ├── Profile/
│       │   ├── Settings/
│       │   ├── Report/
│       │   ├── Admin/
│       │   └── WelcomePage/
│       ├── store/           # Redux slices & store config
│       ├── hooks/           # Custom React hooks
│       └── utils/           # Helpers (SweetAlert wrappers, etc.)
│
├── server/                  # Express API server
│   ├── config/              # Environment & app configuration
│   ├── middlewares/         # Auth & request middlewares
│   ├── models/              # Mongoose schemas (User, Clinic, Session)
│   ├── routes/api/          # REST endpoints (auth, user, clinic, session, recommendation)
│   ├── socket/              # Socket.IO event handlers
│   ├── templates/           # Email templates
│   ├── utils/               # OpenAI/Groq client & helpers
│   ├── predict.py           # YOLOv8 inference script
│   └── exp-2.pt             # Trained YOLO model weights
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **Python** ≥ 3.9 (with `ultralytics` installed for skin detection)
- **MongoDB** (local or Atlas)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Derma-Glow.git
cd Derma-Glow
```

### 2. Setup the backend

```bash
cd server
npm install
```

Create a `.env` file based on the example:

```bash
cp .env.example .env
```

Fill in the required values:

```env
PORT=8000
DB_URL=mongodb://localhost:27017/dermaglow
SECRET=your_jwt_secret_here
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
SMTP_USERNAME=your_email@example.com
SMTP_PASSWORD=your_email_password
OPEN_AI_KEY=your_groq_api_key
OPENWEATHER_API_KEY=your_openweather_api_key
WEATHERAPI_KEY=your_weatherapi_key
```

Install the Python ML dependency:

```bash
pip install ultralytics
```

Start the server:

```bash
npm run server    # development (nodemon)
npm start         # production
```

### 3. Setup the frontend

```bash
cd frontend
npm install
npm run dev
```

The app will be available at **http://localhost:5173** (Vite default).

---

## 📡 API Routes

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Login with email & password |
| `GET`  | `/api/auth/google` | Google OAuth login |
| `GET`  | `/api/users/me` | Get current user profile |
| `PUT`  | `/api/users/me` | Update user profile |
| `GET`  | `/api/clinics` | List all clinics |
| `GET`  | `/api/clinics/:slug` | Get clinic details |
| `POST` | `/api/sessions` | Create a new session |
| `GET`  | `/api/sessions` | List user sessions |
| `POST` | `/api/recommendation` | Get AI skincare recommendations |

---

## 🤖 AI Skin Detection

The platform uses a **custom-trained YOLOv8 model** for real-time skin condition detection:

1. User uploads a face/skin photo through the frontend
2. The backend invokes `predict.py` with the uploaded image
3. YOLOv8 analyzes the image and returns detected conditions with confidence scores
4. Results are passed to the Groq LLM to generate personalized skincare advice

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Saif Ul Rehman** — *Full-stack Developer*
