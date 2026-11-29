<div align="center">

# 🎯 SmartPlacementPredictions
### AI-Based Student Placement Prediction & Career Preparation Platform

**An AI-powered student placement platform combining machine learning predictions, resume analysis, career guidance, and an interactive AI assistant.**

<p>
  <a href="https://github.com/adityaraj150107-star/SmartPlacementPredictions">
    <img src="https://img.shields.io/badge/Project-SmartPlacementPredictions-6C5CE7?style=for-the-badge&logo=github&logoColor=white" alt="SmartPlacementPredictions">
  </a>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-Web%20UI-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/FastAPI-REST%20API-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Machine%20Learning-Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="Scikit-learn">
  <img src="https://img.shields.io/badge/AI-Ollama%20%7C%20Gemini-8E75B2?style=for-the-badge" alt="AI">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
</p>

<p>
  <a href="#-overview">Overview</a> ·
  <a href="#-features">Features</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-installation">Installation</a> ·
  <a href="#-author">Author</a>
</p>

</div>

---

## 📌 Overview

**SmartPlacementPredictions** is an AI/ML-based student placement prediction and career preparation platform developed using Python, Flask, FastAPI, SQLite, and modern frontend technologies.

The platform helps students explore placement outcomes using machine learning algorithms, maintain their academic profile, review resumes, discover career-related information, and prepare for placements with an AI assistant.

The application includes a Flask web interface, a FastAPI backend, persistent SQLite storage, machine learning workflows, and AI capabilities powered primarily by local Ollama models with optional Google Gemini integration.

## 🖥️ Project GUI

A visual overview of the main SmartPlacementPredictions modules. Each screenshot is presented in a clean, titled gallery so visitors can identify the feature before viewing its interface.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>🤖 AI Agent Workspace</strong><br><br>
      <img src="docs/screenshots/AI_Agent_workspace.png" width="100%" alt="AI Agent Workspace">
    </td>
    <td width="50%" align="center">
      <strong>🏢 Career Opportunities</strong><br><br>
      <img src="docs/screenshots/Career_Opportunities.png" width="100%" alt="Career Opportunities">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>📊 Machine Learning Predictions</strong><br><br>
      <img src="docs/screenshots/ML_Predictions.png" width="100%" alt="Machine Learning Predictions">
    </td>
    <td width="50%" align="center">
      <strong>📄 Resume Analyzer</strong><br><br>
      <img src="docs/screenshots/Resume_Analyzer.png" width="100%" alt="Resume Analyzer">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>👤 Student Information</strong><br><br>
      <img src="docs/screenshots/Student_Information.png" width="75%" alt="Student Information">
    </td>
  </tr>
</table>


## 🚀 Features

* 🎯 **Machine Learning Placement Prediction**
  * Predict placement status using student-related academic and profile inputs.
  * Compare four machine learning algorithms: Random Forest, Logistic Regression, Decision Tree, and Support Vector Machine (SVM).
  * Evaluate accuracy, precision, recall, and F1-score on a reproducible train/test split.
  * View model comparison metrics and confusion matrices.
  * Save algorithm evaluation history and individual prediction history per student account.
  * Automatically use a synthetic fallback dataset if the real dataset cannot be downloaded, allowing an offline demonstration.

* 🤖 **AI Agent Workspace**
  * A conversational Smart Placement AI assistant for project guidance, placement preparation, study support, coding, resumes, and career questions.
  * Maintains conversation history for the signed-in user.
  * Supports file and image attachments, photo input on supported devices, and a personal library.
  * Includes web search, deep research, and interactive visualization capabilities.
  * Supports image generation through the configured Gemini image model.
  * Optional voice input and text-to-speech controls in the interface.

* 📄 **Resume Analyzer**
  * Upload a resume for text extraction and AI-assisted review.
  * Supports PDF and DOCX resume files.
  * Uses the configured AI provider to help review resume content and suggest improvements.

* 👤 **Student Information**
  * Maintain a student profile separately from the prediction form.
  * Store course, semester/year, college, academic scores, internship/work experience, and skills.
  * Reuse saved profile information in the student workspace.

* 🏢 **Company Opportunities and Career Preparation**
  * Access the company opportunities and career-related areas available in the dashboard.
  * Use the AI assistant for placement guidance, interview preparation, and career questions.

* 🔐 **Authentication and Account Security**
  * One email-and-password login screen for students and administrators.
  * Student registration with email OTP verification.
  * Forgot-password and password-reset OTP flow.
  * Brute-force protection through OTP attempt limits and API rate limiting.
  * Persistent, expiring, revocable sessions stored in SQLite.
  * Multiple-account switcher with an “Add another account” workflow.
  * Role-based student and admin experiences.

* 🛡️ **Admin Dashboard**
  * Admin user management and account controls.
  * Usage statistics and platform-level overview.
  * Admin actions can revoke sessions when an account is disabled.

* 📱 **Responsive Interface**
  * Responsive HTML, CSS, and JavaScript interface.
  * Dashboard navigation for desktop and mobile.
  * Optional LAN access to open the application from a phone on the same Wi-Fi network.

* 🧪 **Automated Backend Tests**
  * Pytest suite for authentication, OTP lockout, session revocation, admin access, and offline ML fallback behavior.

## 🧠 AI Agent Hub

The dashboard opens with a conversational AI workspace built around one unified **Smart Placement AI Agent**.

The assistant can help with:

* SmartPlacementPredictions project explanation and technical viva preparation.
* Placement preparation, interview questions, and career roadmaps.
* Resume review and improvement suggestions.
* ML concepts and placement prediction explanations.
* Coding, academic, and project-related questions.
* Web search with source links and deep-research reports.
* Interactive charts, diagrams, and visual tools.
* File and image-based questions when the selected AI provider supports them.

### AI Workspace Tools

| Tool | Purpose |
|---|---|
| Add Photos & Files | Attach supported images, PDF, DOCX, code, and text files |
| Take Photo | Capture a photo on supported mobile devices |
| Add from Library | Reuse files saved in the user's private library |
| Create Image | Generate an image through the configured Gemini image model |
| Sketch | Draw with a mouse or finger and send the sketch for AI analysis |
| Web Search | Search the web and summarize results with source links |
| Deep Research | Perform multiple searches and prepare a cited report |
| Visualize | Create interactive charts, diagrams, and tools |

The default language model is **Ollama** (local). **Gemini** can be used as a cloud fallback and is required for image understanding and image generation features. Provider settings are configured in `backend/.env`.

## 🏗️ Project Architecture

The application uses Flask as the browser-facing web interface and proxy, while FastAPI handles authentication, ML prediction, AI, file, and admin API operations. SQLite stores user accounts, sessions, OTP records, student profiles, notifications, activity, prediction history, and model evaluation history.

```text
                    ┌─────────────────────────────┐
                    │       Student / Admin       │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │        Web Browser          │
                    │    HTML / CSS / JavaScript  │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │       Flask Frontend        │
                    │       UI + API Proxy        │
                    │   Session Cookie + CSRF     │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                    ┌─────────────────────────────┐
                    │       FastAPI Backend       │
                    │       REST API Layer        │
                    └──────────────┬──────────────┘
                                   │
          ┌────────────────────────┼────────────────────────┐
          ▼                        ▼                        ▼
  ┌────────────────┐      ┌────────────────┐       ┌────────────────┐
  │ Authentication │      │ ML Prediction  │       │   AI Agent     │
  │ OTP / Sessions │      │ Model Training │       │ Search / Files │
  │ Student / Admin│      │ 4 Algorithms   │       │ Research / LLM │
  └───────┬────────┘      └───────┬────────┘       └───────┬────────┘
          │                       │                        │
          │              ┌────────┴────────┐       ┌───────┴────────┐
          │              ▼        ▼       ▼       ▼                ▼
          │          Random   Logistic  Decision  Ollama         Gemini
          │          Forest  Regression  Tree     Local LLM     Cloud AI
          │
          └────────────────────────┬─────────────────────────────┘
                                   ▼
                    ┌─────────────────────────────┐
                    │        SQLite Database      │
                    │ Users / Sessions / OTP      │
                    │ Profiles / History / Logs   │
                    └─────────────────────────────┘

             Optional integration: Gmail SMTP for email OTP
```

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Python 3.11+** | Core programming language |
| **Flask** | Web interface, browser sessions, and API proxy |
| **FastAPI** | Backend REST API |
| **HTML5** | Web page structure |
| **CSS3** | Responsive styling and dashboard layout |
| **JavaScript** | Frontend interactions and API requests |
| **SQLite3** | Users, sessions, OTPs, profiles, and history |
| **Pandas** | Dataset loading and preparation |
| **Scikit-learn** | ML pipelines, preprocessing, training, and evaluation |
| **Random Forest** | Main trained placement prediction model |
| **Logistic Regression** | Comparison algorithm |
| **Decision Tree** | Comparison algorithm |
| **SVM** | Comparison algorithm |
| **Joblib** | Saving and loading trained ML models |
| **Ollama** | Local language model execution |
| **Google Gemini API** | Optional cloud AI, image understanding, and image generation |
| **DDGS** | Live web search |
| **LangChain / LangChain-Ollama** | LLM-related application dependencies |
| **Pydantic** | API request validation |
| **SlowAPI** | API rate limiting |
| **bcrypt** | Password hashing |
| **Uvicorn** | FastAPI ASGI server |
| **Pytest / HTTPX** | Backend testing |

## 📁 Project Structure

The project is organized into a root launcher, a backend service, and a frontend application.

```text
SmartPlacementPredictions/
│
├── app.py                         # One-command application launcher
│
├── backend/
│   ├── README.md                  # Backend setup and project notes
│   ├── requirements.txt           # Python dependencies
│   ├── .env.example               # Environment configuration template
│   ├── pytest.ini                 # Pytest configuration
│   ├── start_all.bat              # Start the complete application
│   ├── start_backend.bat          # Start only the FastAPI backend
│   ├── main.py                    # FastAPI API, auth, ML, AI, admin
│   ├── database.py                # SQLite users, sessions, OTP, history
│   ├── schemas.py                 # Request and response schemas
│   ├── ml_model.py                # ML training, prediction, evaluation
│   ├── agents.py                  # AI agent, Ollama/Gemini, search, research
│   ├── files.py                   # File validation and text extraction
│   ├── data/                      # Dataset downloaded or generated at runtime
│   ├── models/                    # Trained model and metrics at runtime
│   ├── uploads/                   # Per-user library uploads at runtime
│   └── tests/                     # Pytest backend test suite
│
└── frontend/
    ├── app.py                     # Flask frontend and API proxy
    ├── templates/                 # HTML templates
    └── static/                    # CSS, JavaScript, and static assets
```

> Runtime folders such as `data/`, `models/`, and `uploads/` may be created automatically. The SQLite database is stored in the backend directory as `placement.db`.

## ⚙️ How It Works

### 1. Login and Registration

Students register using their name, email, and password. The application sends an email OTP for verification. Students and administrators use the same login screen; the saved account role determines the destination after login.

### 2. Student Workspace

After login, students access the dashboard and its available areas, including AI Agent, Dashboard, ML Prediction, Company Opportunities, Student Information, Resume Analyzer, Courses & Skills, Projects & Reports, and My Library.

### 3. Student Information

Students can save their academic profile, including course, semester/year, college, CGPA, school scores, internship/work experience, and skills. This profile is stored separately from the ML prediction form.

### 4. ML Prediction

The student enters the required placement-related inputs. The backend validates the data and runs the selected prediction workflow. The UI can compare Random Forest, Logistic Regression, Decision Tree, and SVM evaluation results and display metrics and confusion matrices.

### 5. AI Assistance

The AI Agent sends the user's prompt and supported attachments to the configured AI provider. Ollama is the default local text model; Gemini can be used as a fallback or for image-based requests. Web search, deep research, and visualization tools are also available.

### 6. Resume and File Review

The file service checks the actual uploaded file bytes rather than trusting the filename or browser MIME type. Supported uploads include images, PDF, DOCX, and plain-text/code files. PDF and DOCX text can be extracted for AI-assisted review.

### 7. History and Admin

The backend stores student prediction history and model evaluation history per account. Admin users can manage accounts and review platform usage information.

## 📊 Machine Learning Models

The application includes four algorithms for comparison:

| Algorithm | Role in the Project |
|---|---|
| **Random Forest** | Main trained placement prediction pipeline |
| **Logistic Regression** | Comparison and evaluation |
| **Decision Tree** | Comparison and evaluation |
| **Support Vector Machine (SVM)** | Comparison and evaluation |

### Evaluation Metrics

The evaluation workflow reports:

* **Accuracy** — overall proportion of correct predictions.
* **Precision** — proportion of predicted positive placements that are correct.
* **Recall** — proportion of actual placed cases identified by the model.
* **F1-score** — harmonic mean of precision and recall.
* **Confusion Matrix** — comparison of actual and predicted classes.

The comparison workflow uses the same reproducible train/test split for the algorithms being evaluated. Results depend on the dataset and its quality.

### Dataset and Offline Fallback

The application attempts to download the placement dataset automatically. It retries the download and validates the expected columns and minimum row count.

If the dataset cannot be downloaded and no cached copy is available, the application generates a small synthetic dataset so the project can still run offline.

> **Important:** Predictions trained on synthetic fallback data are for demonstration only. Replace it with a suitable real dataset before interpreting model performance. Placement probability is an estimate, not a guarantee of employment.

## 🧠 AI Model Support

### Local AI — Ollama

Ollama is the default local LLM provider. Install Ollama and download the configured model:

```powershell
ollama pull llama3.2
```

The launcher can start Ollama when it is installed. You can also start it manually:

```powershell
ollama serve
```

Keep Ollama running while using local AI features.

### Cloud AI — Google Gemini

Gemini is optional. It can be used as a cloud fallback and is needed for image understanding and image generation features.

Create an API key through [Google AI Studio](https://aistudio.google.com/apikey), then add it to `backend/.env`.

The image model is configured through `GEMINI_IMAGE_MODEL`; the supplied example uses `gemini-3.1-flash-image`.

## 📦 Installation

### Prerequisites

* Windows 10/11 recommended
* Python 3.11 or newer
* Git recommended
* Ollama for local AI (optional but recommended)
* Gmail account with a Google App Password for email OTP
* Gemini API key for Gemini-powered image and cloud features (optional)

### 1. Clone the Repository

```powershell
git clone https://github.com/adityaraj150107-star/SmartPlacementPredictions.git
```

### 2. Move Into the Project

```powershell
cd SmartPlacementPredictions
```

Open PowerShell in the project root folder—the folder containing `app.py`.

### 3. Create a Virtual Environment

```powershell
python -m venv venv
```

### 4. Activate the Virtual Environment

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run this in the current terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```powershell
pip install -r backend\requirements.txt
```

### 6. Create the Environment File

Copy the supplied example configuration:

```powershell
Copy-Item backend\.env.example backend\.env
notepad backend\.env
```

Set your own strong `FLASK_SECRET_KEY` and `ADMIN_PASSWORD` before the first run. Configure email and Gemini credentials if you want to use those integrations.

## 🔑 Environment Variables

The complete template is available in `backend/.env.example`.

| Variable | Purpose |
|---|---|
| `FLASK_SECRET_KEY` | Flask session signing secret; set a long random value |
| `ADMIN_EMAIL` | Email address for the initial admin account |
| `ADMIN_PASSWORD` | Strong password for the initial admin account |
| `OLLAMA_MODEL` | Local Ollama model; example: `llama3.2` |
| `GEMINI_API_KEY` | Optional Gemini API key |
| `GEMINI_TEXT_MODEL` | Gemini text model; example: `gemini-2.5-flash` |
| `GEMINI_IMAGE_MODEL` | Gemini image model; example: `gemini-3.1-flash-image` |
| `LLM_PROVIDER` | Provider selection: `auto`, `ollama`, or `gemini` |
| `SMTP_HOST` | SMTP server; Gmail example: `smtp.gmail.com` |
| `SMTP_PORT` | SMTP port; Gmail example: `587` |
| `SMTP_USERNAME` | Gmail address used to send OTP emails |
| `SMTP_PASSWORD` | Google App Password, not your normal Gmail password |
| `SMTP_FROM` | Sender email address |
| `LAN_ACCESS` | Set `true` to allow access from devices on the same Wi-Fi |
| `PORT` | Flask website port; default: `5000` |
| `BACKEND_URL` | FastAPI backend URL; default: `http://127.0.0.1:8000` |
| `FLASK_ENV` | `development` or `production` |
| `FLASK_DEBUG` | Enables debug mode only when explicitly set to `true` in development |
| `SESSION_TTL_DAYS` | Session lifetime in days; default: `7` |
| `MAX_OTP_ATTEMPTS` | Wrong OTP attempts allowed; default: `5` |

### Gmail OTP Configuration

For Gmail, create a Google App Password and configure:

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=yourgmail@gmail.com
SMTP_PASSWORD=your_16_character_google_app_password
SMTP_FROM=yourgmail@gmail.com
```

Do not use your normal Gmail password.

### Gemini Image Configuration

```env
GEMINI_API_KEY=your_real_api_key
GEMINI_IMAGE_MODEL=gemini-3.1-flash-image
```

The selected model must be available to your Google account and API project.

> Never commit `backend/.env`, API keys, SMTP credentials, or real passwords to GitHub.

## ▶️ Run the Application

The project is designed to start through **one command** from the repository root.

```powershell
python app.py
```

The launcher starts the application services, starts Ollama when available, launches the FastAPI backend and Flask website, and opens the browser.

Open the website:

**http://127.0.0.1:5000**

The FastAPI backend runs internally on port 8000. You normally use the Flask website on port 5000.

The first run may take longer because the ML model and dataset are initialized.

### Optional Batch Launcher

You can also use:

```powershell
backend\start_all.bat
```

To run only the FastAPI backend:

```powershell
backend\start_backend.bat
```

### Use the Application on Your Phone

1. Set `LAN_ACCESS=true` in `backend/.env`.
2. Run `python app.py`.
3. Read the phone/LAN URL printed in the terminal.
4. Open that address on your phone while it is connected to the same Wi-Fi network.

## 🔑 Default Admin Setup

Before the first backend startup, configure your own admin credentials in `backend/.env`:

```env
ADMIN_EMAIL=admin@smartplacement.local
ADMIN_PASSWORD=UseYourOwnStrongPassword
```

The admin account is created in SQLite during database initialization. Replace the example values with a strong, unique password before running the application.

## 🧪 Running the Tests

The backend includes a pytest suite. Run it from the project root:

```powershell
pip install -r backend\requirements.txt
pytest backend
```

The tests use an isolated test application/database and cover authentication, OTP lockout, session revocation, admin access control, and offline ML fallback behavior.

## 🩺 Quick Diagnostics

If the project has startup or configuration problems, run the diagnostic script from the project root:

```powershell
python diagnose_project.py
```

It checks required project files, installed dependencies, the presence of `backend/.env`, and whether the main application ports are occupied. It does not print secret values.

## 🔒 Security Notes

This version includes several protections for a student project:

| Area | Implementation |
|---|---|
| Login sessions | Stored in SQLite, hashed at rest, expire after the configured TTL, and can be revoked |
| OTP protection | OTP expires and locks after repeated incorrect attempts |
| Authentication rate limits | Auth endpoints are rate-limited per IP |
| AI endpoint rate limits | Assistant, search, and image-generation endpoints are rate-limited |
| Password storage | Passwords are hashed with bcrypt |
| Browser token handling | Auth token is kept server-side; browser uses an HttpOnly session cookie |
| CSRF | State-changing browser API requests require a CSRF token |
| Cookies | HttpOnly and SameSite=Lax; Secure in production |
| Security headers | X-Content-Type-Options, X-Frame-Options, Referrer-Policy, and HSTS in production |
| File uploads | File type is checked from actual file bytes, not only the supplied filename or MIME type |

For a real production deployment, also configure HTTPS/TLS, a reverse proxy, monitoring, structured logs, secure secret management, backups, and a full security review.

## 🎯 Use Cases

* 🎓 Students exploring placement-related ML predictions.
* 📄 Students reviewing and improving their resumes.
* 🧑‍💻 Students preparing for technical interviews and project viva.
* 📚 Students seeking academic and coding assistance.
* 🏢 Students exploring career and company-related information.
* 🧠 Developers learning Flask, FastAPI, SQLite, Scikit-learn, and LLM integration.
* 🛡️ Learners exploring authentication, OTP security, rate limiting, CSRF, and session management.

## 🔮 Future Improvements

* [ ] Add more placement datasets and document dataset provenance.
* [ ] Add model explainability and feature-importance visualizations.
* [ ] Expand the ML comparison and reporting dashboard.
* [ ] Improve resume scoring and role-specific recommendations.
* [ ] Add more career and company data integrations.
* [ ] Add deployment automation and production monitoring.
* [ ] Expand automated tests and accessibility coverage.

## ⚠️ Disclaimer

SmartPlacementPredictions is an educational AI/ML and placement-preparation project.

Placement predictions are statistical estimates based on the dataset and input features. They are **not a guarantee of employment, selection, or future career outcomes**. If the synthetic fallback dataset is used, its predictions are for demonstration only and should not be treated as meaningful real-world placement estimates.

AI-generated resume feedback, career guidance, web research, and other responses may be incomplete or inaccurate. Review important decisions independently. Do not upload confidential personal documents or secrets unless you understand the local/cloud AI provider configuration.

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

Suggestions, feedback, and improvements are welcome!

## 👨‍💻 Author

<div align="center">

### Aditya Raj

[![GitHub](https://img.shields.io/badge/GitHub-adityaraj150107--star-181717?style=for-the-badge&logo=github)](https://github.com/adityaraj150107-star)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-FFB000?style=for-the-badge&logo=googlechrome&logoColor=black)](https://adityaraj150107-star.github.io/Aditya_Raj_Portfolio/)

[**View SmartPlacementPredictions Repository →**](https://github.com/adityaraj150107-star/SmartPlacementPredictions)

</div>

---

<div align="center">
  <sub>Built with Python, Machine Learning, and AI for student placement preparation.</sub>
</div>
