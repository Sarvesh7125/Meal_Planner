# 🥗 Meal Prep Planner

A full-stack meal planning app. Give it your pantry items and dietary goals — it fetches real recipes from Spoonacular, then uses Groq (LLaMA 3) to plan your week, generate a grocery list, and write a short nutritionist's summary.

## Stack

- **Backend**: FastAPI + SQLAlchemy (SQLite) + Groq + Spoonacular
- **Frontend**: React + Vite (plain CSS, no UI library)

---

## Quick Start

### 1. Get API Keys (both free)

- **Groq**: https://console.groq.com
- **Spoonacular**: https://spoonacular.com/food-api (500 req/day free tier)

### 2. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit .env and paste your API keys

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

uvicorn app.main:app --reload
# Runs at http://localhost:8000
```

### 3. Frontend Setup

```bash
cd frontend
npm install
npm run dev
# Runs at http://localhost:3000
```

Open **http://localhost:3000** in your browser.

---

## API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/plan` | Generate a new 7-day meal plan |
| `POST` | `/api/meal/swap` | Swap a single meal slot |
| `GET` | `/api/plan/{id}` | Retrieve a saved plan |
| `GET` | `/api/history` | List recent plans |
| `GET` | `/api/health` | Health check |

### Sample `POST /api/plan` payload

```json
{
  "pantry_items": ["chicken", "eggs", "rice", "spinach", "garlic"],
  "diet": "none",
  "calories": 2000,
  "protein": "80g",
  "restrictions": "none",
  "servings": 2
}
```

Interactive docs: http://localhost:8000/docs

---

## Project Structure

```
meal-prep-app/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/config.py          # env / settings
│   │   ├── models/plan.py          # SQLAlchemy model
│   │   ├── schemas/plan.py         # Pydantic schemas
│   │   ├── db/database.py          # DB session + init
│   │   ├── services/
│   │   │   ├── spoonacular.py      # Recipe API
│   │   │   ├── llm.py              # Groq calls
│   │   │   └── plan_service.py     # Orchestration
│   │   └── routers/plans.py        # Route handlers
│   ├── requirements.txt
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── App.jsx                 # Main app + state
    │   ├── components/
    │   │   ├── PlanForm.jsx
    │   │   ├── MealPlanView.jsx
    │   │   ├── GroceryList.jsx
    │   │   ├── SummaryCard.jsx
    │   │   ├── HistoryPanel.jsx
    │   │   └── TagInput.jsx
    │   ├── services/api.js
    │   └── styles/index.css
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## Notes

- Spoonacular may return fewer recipes on the free tier — the LLM fills gaps using your pantry items directly.
- Plans are saved to `meal_prep.db` (SQLite) in the backend folder.
- To use PostgreSQL later, set `DATABASE_URL=postgresql://...` in `.env` and remove the `check_same_thread` arg in `database.py`.
