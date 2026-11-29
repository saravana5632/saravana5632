<div align="center">

# Hi, I'm SaravanaKumar G 👋

### B.Tech (CSBS) @ Panimalar Engineering College · AI/ML & Full-Stack Developer

Building end-to-end **Machine Learning systems**, **Gemini-powered web applications**, and **full-stack TypeScript platforms** — from feature engineering and backend APIs to cloud deployment.

[![Portfolio](https://img.shields.io/badge/Portfolio-saravana5632.in-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://saravana5632.in)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-saravana5632-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saravana5632)
![Location](https://img.shields.io/badge/Chennai%2C%20India-Open%20to%20Opportunities-10B981?style=for-the-badge)

</div>

---

## About Me

- 🎓 **B.Tech in Computer Science and Business Systems (CSBS)** at Panimalar Engineering College, Chennai
- 🤖 Focused on **applied AI/ML & full-stack engineering** — taking models from notebooks and LLM APIs into production-ready `Flask`, `Express.js`, and `React + TypeScript` systems
- 🏆 **Hackathon builder & team lead** across **Rush Hour 2026**, **SIMATS Chennai Hackathon**, and **Sustain-a-thon 2026**
- 🧩 Grounded in **Java**, relational databases (`PostgreSQL`, `MySQL`, `Turso/SQLite`), and Data Structures & Algorithms

---

## Featured Projects

| Project | What It Does | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **[TechPath](https://github.com/saravana5632/techpath)** *(Private Repo)* | AI-powered CS career & placement preparation platform featuring a Gemini ATS resume analyzer, multi-turn Technical/HR AI mock interviewer with scoring, learning roadmaps, practice problems, and company/application tracking | `React 19` `TypeScript` `Vite` `Tailwind CSS` `Express.js` `MongoDB` `Firebase` `Gemini API` | [Repo (Private)](https://github.com/saravana5632/techpath) |
| **[Traffic Intelligence](https://github.com/saravana5632/Traffic-intelligence)** | Full-stack urban traffic forecasting platform with junction analytics, congestion tiers, risk scoring (0–100), and AI recommendations | `React` `Vite` `Python` `Flask` `XGBoost` | [Repo](https://github.com/saravana5632/Traffic-intelligence) · [Live App](https://traffic-intelligence5632.vercel.app/) |
| **[CodeLabEdu](https://github.com/saravana5632/codelabedu)** | Open-source academic coding assessment platform with student/faculty dashboards, automated test-case evaluation, exam timers, and malpractice restrictions | `React` `TypeScript` `Vite` `Node.js` `Express` `Drizzle ORM` `Turso/SQLite` | [Repo](https://github.com/saravana5632/codelabedu) |
| **[AI Health Care](https://github.com/saravana5632/ai-health-care)** | Full-stack AI healthcare platform with a Gemini-powered health assistant API, biometric context, Firebase authentication, PostgreSQL persistence, interactive charts, and PDF export | `React 19` `TypeScript` `Express` `Gemini API` `Drizzle ORM` `PostgreSQL` `Firebase` `Recharts` `Three.js` | [Repo](https://github.com/saravana5632/ai-health-care) |
| **[ProblemChain (`RUSH_HOUR_2026`)](https://github.com/saravana5632/RUSH_HOUR_2026)** | AI-powered civic issue verification & startup opportunity ecosystem converting community reports into local business opportunities *(Team Lead & AI/ML Engineer)* | `React 19` `TypeScript` `Tailwind CSS` `Express.js` `Python` `ML` | [Fork](https://github.com/saravana5632/RUSH_HOUR_2026) · [Upstream](https://github.com/RONALD-REX-7/RUSH_HOUR_2026) · [Live App](https://rush-hour-2026.vercel.app) |
| **[EcoMind](https://github.com/saravana5632/EcoMind)** | Dual-app AI sustainability & AgTech ecosystem (*EcoMind Agri* + *EcoMind Fresh*) connecting farmers, landlords, logistics, and customers *(SIMATS Hackathon)* | `React` `TypeScript` `Vite` `Node.js` `Firebase` `AI/ML` | [Repo](https://github.com/saravana5632/EcoMind) |
| **[BuyerProof AI (`sustain-a-thon`)](https://github.com/saravana5632/sustain-a-thon)** | AI buyer validation platform estimating purchase intent and willingness-to-pay before product launch *(Sustain-a-thon 2026 · Impact Coders)* | `React 19` `TypeScript` `Vite` `Express` `Gemini API` `Python` `ML` | [Repo](https://github.com/saravana5632/sustain-a-thon) |

---

## Architecture Highlights

### 1. [Traffic Intelligence](https://github.com/saravana5632/Traffic-intelligence) — End-to-End ML Forecasting Pipeline

```mermaid
flowchart LR
    A["Historical CSV (Junctions & Timestamps)"] --> B["Feature Engineering (Time, Lag & Rolling Stats)"]
    B --> C["XGBRegressor (Chronological 80/20 Split)"]
    C --> D["Serialized Model (models/traffic_model.pkl)"]
    D --> E["Flask REST API (Render: /api/predict)"]
    F["React + Vite UI (Vercel Dashboard)"] <-->|"HTTPS JSON"| E
```

| Stage | Module / Layer | Technical Implementation |
| :--- | :--- | :--- |
| **1. Feature Engineering** | `ml/preprocess.py` | Generates temporal (`hour`, `day_of_week`, `month`, `year`), calendar (`is_weekend`, `is_peak_hour`), lag (`lag_1`, `lag_2`, `lag_3`, `lag_24`), and rolling mean (`3`, `6`, `24`) features |
| **2. Model Training** | `ml/train.py` | Trains `XGBRegressor` (`reg:squarederror`, `500` estimators, `max_depth=8`, `lr=0.05`) on a chronological unshuffled 80/20 split; evaluated with `MAE`, `RMSE`, and `R²` |
| **3. Analytics & Scoring** | `backend/app.py` (Render) | Serves `POST /api/predict`, computes congestion tier (`LOW` / `MODERATE` / `HIGH` / `CRITICAL` vs. historical baseline), Risk Score (`0–100`), peak-hour detection, and recommendations |
| **4. Client Dashboard** | `frontend/src/` (Vercel) | `React` + `Vite` interface (`App.jsx`, `AnalyticsDashboard.jsx`) for interactive junction prediction and historical comparison |

---

### 2. [CodeLabEdu](https://github.com/saravana5632/codelabedu) — Full-Stack Assessment & Evaluation Architecture

```mermaid
flowchart LR
    S["Student Portal (Editor, Timer, Copy-Paste Guard)"] --> API["Express.js REST API (JWT + Role Middleware)"]
    F["Faculty Portal (Test Builder & Analytics)"] --> API
    API --> EVAL["Test-Case Evaluator (Run & Submit Pipeline)"]
    API --> ORM["Drizzle ORM"]
    EVAL --> ORM
    ORM --> DB["Turso / LibSQL / SQLite"]
```

| Layer | Module / Stack | Technical Implementation |
| :--- | :--- | :--- |
| **1. Role-Based UI** | `React`, `TypeScript`, `Vite` | Separate student (`TestSelectionPage.tsx`, `CodingPage.tsx` with draft auto-save, dynamic timer, copy-paste blocks) and faculty (`DashboardHome.tsx`, `TestManagement.tsx`, `TestAnalytics.tsx`) workflows |
| **2. API & Auth Guard** | `Node.js`, `Express.js`, `JWT` | Protected routes under `/api/auth`, `/api/assessments`, `/api/student`, `/api/faculty`, and `/api/analytics` enforced by `authMiddleware.ts` |
| **3. Evaluation Engine** | `controllers/student.ts` & `faculty.ts` | Executes algorithm submissions (Binary Search, Merge Sort, Quick Sort) against multi-case inputs, captures execution metrics, and calculates scores |
| **4. Relational Schema** | `Drizzle ORM` + `Turso / SQLite` | Typed relational tables connecting `students`, `faculty`, `tests`, `questions`, `test_cases`, `submissions`, `submission_statistics`, `test_completions`, and `test_analytics` |

---

### 3. [TechPath](https://github.com/saravana5632/techpath) — AI Career Guidance & Mock Interview Pipeline

```mermaid
flowchart LR
    U["Student & Admin React 19 UI"] --> API["Express.js API (JWT + Firebase Auth)"]
    API --> ATS["ATS Resume Analyzer (/api/analyze-resume)"]
    API --> INT["Multi-Turn AI Interviewer (/api/mock-interview/*)"]
    ATS --> GEM["Google Gemini API (Structured JSON Output)"]
    INT --> GEM
    API --> DB["MongoDB (Mongoose) + Firestore"]
```

| Module | Endpoints / Pages | Technical Implementation |
| :--- | :--- | :--- |
| **1. Placement Portal** | `StudentLearning`, `Practice`, `Companies`, `Applications`, `AdminDashboard` | Full-stack `React 19` + `TypeScript` + `Tailwind CSS` workspace for roadmaps, practice problems, certificates, and application tracking |
| **2. ATS Resume Analyzer** | `POST /api/analyze-resume` | Evaluates resumes against optional Job Descriptions via Gemini structured JSON schemas (`score`, `strengths`, `weaknesses`, `missingSkills`, `keywordAnalysis`) |
| **3. AI Mock Interviewer** | `POST /api/mock-interview/{start,message,feedback}` | Conducts multi-turn Technical & HR rounds and generates structured `0–100` performance ratings plus suggested model answers |
| **4. Persistence & Auth** | `server/routes/*`, `MongoDB`, `Firebase` | Combines `Mongoose` models, `JWT` auth routes, and `Firestore` security rules |

---

## More Builds & Problem Solving

### Deployed ML Web Apps & Notebooks
- **[IPL Win Predictor](https://github.com/saravana5632/IPL_win_prediction)** — Match win probability web app (`Python`, `app.py`, `pipe.pkl`) deployed on [Vercel](https://ipl-win-prediction-phi.vercel.app)
- **[Employee Attrition Predictor](https://github.com/saravana5632/Employee_Attrition_Prediction)** — HR attrition risk prediction web app (`Python`, `app.py`, `attrition_model.pkl`, `scaler.pkl`) deployed on [Vercel](https://employee-attrition-prediction-jrfc.vercel.app)
- **Applied ML Notebooks** — Predictive modeling repositories for [Diabetes Prediction](https://github.com/saravana5632/Diabetes_Prediction), [Loan Eligibility Prediction](https://github.com/saravana5632/Loan-Eligibility-prediction), and [Breast Cancer Prediction](https://github.com/saravana5632/Breast-Cancer-Prediction)

### Software Systems & DSA
- **[College Bus Management System](https://github.com/saravana5632/college-bus-management-system)** — Desktop route & schedule CRUD application with CSV import and duplicate validation built with **Java Swing, JDBC, and MySQL**
- **[LeetCode Solutions](https://github.com/saravana5632/leet-code-solutions)** & **[Number Problems](https://github.com/saravana5632/number-problems)** — Data structures, algorithms, and logical problem-solving implemented in **Java**

---

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)

**AI / ML & Data**

![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square)
![Google Gemini](https://img.shields.io/badge/Google_Gemini_API-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

**Frontend & Backend**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Databases & Deployment**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Turso](https://img.shields.io/badge/Turso-4FF8D2?style=flat-square&logo=turso&logoColor=black)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Drizzle ORM](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

---

## Connect

- 🌐 **Portfolio:** [saravana5632.in](https://saravana5632.in)
- 💼 **LinkedIn:** [linkedin.com/in/saravana5632](https://www.linkedin.com/in/saravana5632)
- 💻 **GitHub:** [github.com/saravana5632](https://github.com/saravana5632)

<div align="center">

*Build · Measure · Ship · Learn*

</div>
