# 🏋️‍♂️ Nutrition and Fitness Tracker

A full-stack web application for tracking daily activity and health metrics through interactive analytics. The current version is a working demo: a React dashboard backed by a FastAPI service that serves cleaned Fitbit activity data. Manual logging and user accounts are next on the roadmap (see below).

🚀 **Live App:** https://nutrition-and-fitness-tracker-kappa.vercel.app  
⚡ **API Docs:** https://nutrition-and-fitness-tracker-0jo4.onrender.com

---

## 📸 Dashboard Preview

![NutriFit Dashboard](./frontend/src/assets/dashboard-preview.png)
*Dark-mode analytics dashboard showing step progress, calorie expenditure, water intake, sleep, and weekly activity trends.*

---

## 🎯 Features

* **Interactive dashboard:** step, calorie, water and sleep summary cards with progress against daily targets.
* **Data visualisation:** charts built with Recharts for weekly steps and calories, plus a macronutrient distribution view.
* **Data pipeline:** Fitbit activity data cleaned with Pandas, stored in SQLite and served through a FastAPI REST API.
* **Auto-generated API docs:** interactive Swagger UI available at /docs.

Planned

[ ] Forms for logging meals, workouts and activity manually.
[ ] User accounts and authentication.
[ ] Dashboard driven by each user's own data.
[ ] Personal goal setting and progress tracking.

---

## 🛠️ Tech Stack

* **Frontend:** React, Vite, Tailwind CSS, Recharts, JavaScript (ES6+)
* **Backend:** Python, FastAPI, SQLite, Pandas
* **Deployment & Hosting:** Vercel (Frontend), Render (Backend)
* **Tooling:** Git, GitHub, Visual Studio Code

---

## 📊 Dataset

The backend uses cleaned Fitbit Fitness Tracker data (public Kaggle dataset, 2016) as benchmark health metrics.

| Metric | Sample Values |
| :--- | :--- |
| **Cleaned Records** | 396 rows |
| **Average Daily Steps** | ~7,637 |
| **Data range** | 12 April – 12 May 2026 |

### Sample

| ActivityDate | TotalSteps | Calories |
| :--- | :--- | :--- |
| 2016-04-12 | 13,162 | 1,985 |
| 2016-04-13 | 10,735 | 1,797 |
| 2016-04-14 | 10,460 | 1,776 |

🔗 [View Cleaned Fitbit Data Set File](./backend/data/cleaned/daily_activity_cleaned.csv)

---

## 🏁 Getting Started

### Prerequisites
* **Node.js** (v18 or higher)
* **Python** (v3.10 or higher)
* **Git**

---

## 📦 Local Setup Guide

### 1. Clone the Repository
```bash
git clone https://github.com/Eude06/Nutrition-and-Fitness-tracker.git
cd Nutrition-and-Fitness-tracker

### 2. Start the backend
```bash
cd backend
python -m venv venv

# macOS / Linux
source venv/bin/activate
# Windows
venv\Scripts\activate

pip install -r requirements.txt
uvicorn main:app --reload

The API runs at http://127.0.0.1:8000, with interactive docs at http://127.0.0.1:8000/docs.

3. Start the frontend
In a second terminal:

```bash
cd frontend
npm install
npm run dev

The app runs at http://localhost:5173.

🗺️ Roadmap
[ ] Manual meal and workout logging
[ ] User registration and login
[ ] Per-user dashboards
[ ] Goal setting and streak tracking

👤 Author

Eude Milomo: GitHub(https://github.com/Eude06) · Portfolio(https://eude06.github.io/portfolio/)