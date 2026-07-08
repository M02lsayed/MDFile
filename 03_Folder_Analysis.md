# Enterprise Project Audit: Folder-by-Folder Analysis

This document provides a comprehensive analysis of every directory within the Vehicle Valuation System project. It outlines the purpose, contents, interactions, and importance of each folder.

---

## 1. Root Directory (`/`)
- **Purpose:** The main entry point of the project. It holds global configurations, documentation, orchestration scripts, and high-level submodules.
- **Importance:** CRITICAL. Defines the environment and boot sequence.
- **Files of Interest:**
  - `README.md` & `PROJECT_STRUCTURE.md`: Core documentation.
  - `setup_and_run.bat` & `run_server.bat`: Automates Git cloning, virtual environment creation, dependency installation, and server startup.
  - `.gitignore`, `.env`: Configuration and exclusion rules.
  - `clean_columns.py`: A global script for standardizing dataset columns.

---

## 2. `/client` (Frontend Application)
- **Purpose:** Houses the React-based Single Page Application (SPA).
- **Execution Order:** Loaded by the browser after `npm start` initializes the Webpack dev server. Communicates dynamically with `/server` via REST API.
- **Dependencies:** React, React-Router, Chart.js.
- **Subdirectories:**
  - `/client/public`: Contains static assets.
    - `/public/css`: Vanilla CSS stylesheets (`global.css`, `all.min.css`).
    - `/public/Photo`: Image assets (e.g., `bg.jpg`, `car.png`).
    - `/public/webfonts`: FontAwesome typography files.
  - `/client/src`: The core React source code.
    - `/src/components`: Reusable UI elements (`Navbar.js`, `Footer.js`, `CarThumbnail.js`).
    - `/src/pages`: Complex route-based views (`Home.js`, `AdminLayout.jsx`, `VehiclePrice.js`).
    - `/src/css`: Component-specific stylesheets.
    - `/src/services`: API abstraction layers (`apiService.js`).
    - `/src/utils`: Helper functions (`formatters.js`).
- **Technical Debt:** Mix of `.js` and `.jsx` extensions. Styles are heavily reliant on vanilla CSS rather than modularized CSS (CSS Modules) or utility frameworks (Tailwind), which can lead to global scope pollution.

---

## 3. `/server` (Backend Application)
- **Purpose:** The core API layer, handling data requests, logic execution, and administration endpoints.
- **Execution Order:** Bootstrapped first by `run_server.bat` using Uvicorn. Must be healthy before the frontend is considered active.
- **Dependencies:** FastAPI, Uvicorn, Pandas.
- **Files of Interest:**
  - `main.py`: The entry point for the FastAPI application. Handles routing and core logic.
  - `server.js`: Legacy Node.js implementation of the API.
  - `requirements.txt`: Python dependencies.
  - Various `fix_*.py`, `clean_*.py`, `patch_*.py` scripts: Suggests heavy manual data patching and database migration logic stored alongside application logic.
- **Subdirectories:**
  - `/server/routes`: Legacy Express routes (`recommendations.js`).
  - `/server/data`: Local storage for the backend runtime (contains `data.csv` and backups).
- **Interactions:** Exposes endpoints on port 8000, consumed by `/client`. Executes subprocesses in `/scraper`.

---

## 4. `/cars_model` (Machine Learning & Core Data Engine)
- **Purpose:** The analytical heart of the system. Contains serialized models, training pipelines, and dataset versioning metadata.
- **Files of Interest:**
  - `api_adapter.py`: A bridge script initially designed to allow the legacy Node.js server to interface with Python ML logic.
- **Subdirectories:**
  - `/cars_model/data`: Central storage for ML operations.
    - `cars.db`: SQLite database.
    - `cars.xlsx`, `cars_cleaned.xlsx`: Tabular datasets.
    - `/data/models`: Serialized machine learning models.
    - `/data/snapshots`: Version-controlled CSV dumps of the dataset over time (`snap_1783381452.csv`).
    - Various metadata files (`column_metadata.json`, `model_registry.json`).
  - `/cars_model/new_car` & `/cars_model/used_car`: Segmented logic for training models specifically for new (zero km) vs. used vehicles. Contains localized training scripts (`train_model.py`) and specific dataset partitions.

---

## 5. `/scraper` (Data Pipeline)
- **Purpose:** Autonomous agents designed to scrape external websites (like Hatla2ee) to update the primary dataset.
- **Execution Order:** Triggered on-demand via the Admin API (`/api/admin/scraper/start`) or via scheduled cron jobs defined in `scraper_schedules.json`.
- **Files of Interest:**
  - `scraper.py`: The main scraping bot.
  - `cleaner.py`: Normalizes raw scraped data before database ingestion.
  - `dynamic_pipeline.py` & `to_database.py`: Handles ETL (Extract, Transform, Load) logic.
  - State and Config JSONs (`scraper_state.json`, `scraper_command.json`): Used for inter-process communication between the FastAPI backend and the independent scraping subprocess.
- **Interactions:** Fetches HTML, parses DOM, standardizes fields, and appends rows to `/data/cars.xlsx`.

---

## 6. `/data` (Global Data Store)
- **Purpose:** A high-level data directory.
- **Contents:** `cars.db` (SQLite), `cars.xlsx`, `working_cars.xlsx`.
- **Note:** There is structural redundancy between `/data`, `/server/data`, and `/cars_model/data`. This indicates technical debt where different subsystems might be reading from fragmented sources.

---

## 7. `/scripts` (Utility Scripts)
- **Purpose:** Developer utilities for testing, database fixing, and environment validation.
- **Contents:** `fix_db.py`, `test_api.js`, `get_test_cars.py`.
- **Execution:** Run manually by developers via terminal. Not part of the production boot sequence.

---

## Summary of Architectural Cohesion
The folder structure reveals a system transitioning from an older architecture (Node.js/Express) to a modern data-science-centric architecture (Python/FastAPI). While functional, the separation of concerns could be improved (e.g., consolidating the scattered `/data` directories and deprecating the legacy `.js` backend files).
