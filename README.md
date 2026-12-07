# patient-management-fastapi

A FastAPI-based Patient Management System API with Pydantic validation, BMI calculation, and JSON file storage.

## Features

- View all patients (`GET /about`)
- View a single patient by ID (`GET /patient/{patient_id}`)
- Sort patients by `height`, `weight`, or `bmi` (`GET /sort`)
- Create a new patient (`POST /create`)
- Update an existing patient (`PUT /edit/{patient_id}`)
- Delete a patient (`DELETE /delete/{patient_id}`)

## How to Run

```powershell
.\myenv\Scripts\Activate.ps1
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the interactive Swagger UI.
