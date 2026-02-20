# 🏎️ F1 Telemetry & API Reliability System

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

A high-performance REST API engineered to aggregate, cache, and strictly validate upstream Formula 1 race telemetry data. 

While this project utilizes motorsport data, its core focus is on **Quality Engineering (QE) and Backend Reliability**. It demonstrates robust API contract validation, latency benchmarking, and automated testing pipelines.

##  Architecture & Features
* **FastAPI Backend:** Asynchronous data fetching from the upstream Jolpica F1 API.
* **Middleware Benchmarking:** Custom tollbooth middleware that intercepts requests, tracks execution time, and injects performance latency directly into HTTP response headers (Baseline: ~660ms).
* **Strict Contract Validation:** Utilizes Pydantic to enforce strict data types and structural integrity for incoming driver standings and constructor payloads.
* **Automated QA Suite (`pytest`):** Built-in `TestClient` scripts that continuously validate:
  * HTTP Status reliability
  * Benchmarking thresholds
  * JSON Schema contracts
  * Domain logic accuracy (e.g., verifying 2025 constructor mappings like Carlos Sainz at Williams)
* **Data Visualization:** Pandas and Seaborn integration to dynamically render the cached SQL data into a color-coded dashboard.

##  Quick Start

**1. Clone the repository and install dependencies:**
```bash
git clone [https://github.com/gantayat03/F1_telemetry_analytics.git](https://github.com/gantayat03/F1_telemetry_analytics.git)
cd F1_telemetry_analytics
pip install -r requirements.txt
```

**2. Boot the API Server:**
```bash
uvicorn main:app --reload
```
*The interactive OpenAPI UI will be available at `http://127.0.0.1:8000/docs`*

**3. Run the Automated Test Suite:**
```bash
pytest -v
```

##  Dashboard Preview
*<img width="1029" height="658" alt="image" src="https://github.com/user-attachments/assets/a45313c8-6031-4e13-90e2-ab20e610f29a" />*

---
*Built by Shreya Gantayat*
