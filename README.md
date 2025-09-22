# Medicine Recommendation App

## 📌 Project Aim

The main aim of this project is to build a **Medicine Recommendation System** that suggests appropriate medicines based on a user’s symptoms and medical conditions. It maps symptoms → conditions → medicines → precautions using structured datasets and a SQLite database.

## 🎯 Outcomes

* Provides **medicine recommendations** for given symptoms or conditions.
* Suggests **precautions and additional advice** linked to conditions.
* Offers a **backend API** for programmatic access.
* Includes a **Streamlit frontend** for user-friendly interaction.
* Uses structured data (CSV + SQLite) for reliable recommendations.

## 🗂 Project Structure

```
medicine-recommend-app-main/
 ├── medicine.db                # SQLite database
 ├── backend/                   # Backend API & logic
 │   ├── app.py                  # Main backend app (FastAPI/Flask)
 │   ├── db.py                   # Database connection
 │   ├── init_db.py              # Database initialization
 │   ├── models.py               # Database models
 │   ├── schemas.py              # Data validation schemas
 │   ├── expanded_condition_medicine.csv
 │   ├── expanded_condition_precautions.csv
 │   ├── expanded_medicines.csv
 │   ├── expanded_symptom_condition.csv
 │   ├── requirements.txt        # Backend dependencies
 │   └── .env                    # Environment variables
 ├── frontend/                  # Frontend app (Streamlit)
 │   ├── app.py                  # Streamlit app entry point
 │   ├── requirements.txt        # Frontend dependencies
 │   └── .streamlit/secrets.toml
```

## ⚙️ Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/yourusername/medicine-recommend-app.git
   cd medicine-recommend-app-main
   ```

2. Setup backend:

   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn app:app --reload
   ```

3. Setup frontend:

   ```bash
   cd frontend
   pip install -r requirements.txt
   streamlit run app.py
   ```

## 🚀 Usage

* Open the **Streamlit frontend** in your browser (default: `http://localhost:8501`).
* Enter symptoms or select conditions.
* Get recommended medicines and precautions.

## 🛠 Tech Stack

* **Backend:** FastAPI / Flask (Python)
* **Frontend:** Streamlit
* **Database:** SQLite
* **Data:** CSV files (symptom-condition, condition-medicine, precautions)





