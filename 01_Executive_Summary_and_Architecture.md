# Enterprise Project Audit: Executive Summary & Architecture

## 1. Executive Summary

### What is this project?
The **Vehicle Valuation System (AutoVal)** is a full-stack, data-driven web application designed to estimate vehicle prices, offer data-backed car recommendations, and present market statistics based on historical and scraped car advertisement data. 

### Why was it built?
The project was created to provide a reliable, automated tool for evaluating car prices based on real market data. Instead of relying on manual appraisals or guesswork, the system utilizes a vast dataset of vehicle specifications and prices to produce quantitative valuations.

### What problem does it solve?
In the automotive market (specifically targeting the Egyptian market, evidenced by the `Price_EGP` metric and scraping from platforms like Hatla2ee), vehicle pricing is often opaque. Buyers and sellers struggle to determine "fair" market values. This project solves this by standardizing valuation through similarity algorithms and machine learning, defining whether a price is a "good deal", "fair", or "overpriced".

### Who are its users?
- **Car Buyers:** Seeking to verify if a listed car is priced fairly.
- **Car Sellers:** Looking to determine an optimal listing price for their vehicle.
- **Market Analysts / Dealers:** Requiring aggregate statistics, price distributions, and market trends.

### Main Business Goals
- Deliver highly accurate, data-backed vehicle price estimates.
- Provide a platform for market insight generation (price distributions, brand popularity).
- Automate the ingestion of new car data through continuous web scraping.

### Main Technical Goals
- Build a robust data pipeline capable of cleaning, normalizing, and storing raw scraped data.
- Develop an efficient inference engine that can quickly match user input against historical datasets (using pandas and custom similarity algorithms).
- Create a responsive, intuitive, and interactive user interface.

### Current Project Status & Completion Percentage
Based on the file tree and code structure:
- **Status:** Functional Beta / Production-Ready MVP. 
- **Completion Percentage:** Estimated at ~85-90%. The core APIs, frontend UI, scraping pipelines, and AI models are integrated. However, there are remnants of architectural pivots (e.g., an older Node.js `server.js` alongside the active FastAPI `main.py`), and mock data flags are present, indicating ongoing refinement.

### Overall Architecture Overview
The system follows a classic **Client-Server Architecture** with a dedicated Data/ML pipeline operating in the background. 
- **Frontend:** A Single Page Application (SPA) built with React.
- **Backend:** A high-performance REST API built with Python (FastAPI).
- **Data Layer:** A combination of CSV files (`data.csv`, `cars.xlsx`) and an SQLite database (`cars.db`).
- **Data Engineering:** Separate modules for web scraping (`scraper/`) and machine learning (`cars_model/`).

---

## 2. Project Architecture

### Architecture Pattern
The project employs a **Layered Monolithic Architecture** with strong modular segregation:
1.  **Presentation Layer:** React (`client/`) handles user interactions and visualizations (Chart.js).
2.  **Application / API Layer:** FastAPI (`server/main.py`) acts as the central router, validating requests and orchestrating business logic.
3.  **Business Logic / Inference Layer:** Algorithms embedded in `main.py` and `cars_model/api_adapter.py` calculate similarity scores and median prices.
4.  **Data Access Layer:** Pandas dataframes and SQLite connections query the underlying data files.
5.  **Offline Processing Layer:** Independent Python scripts handle web scraping (`scraper.py`) and model training (`train_model.py`).

*(Note: There is evidence of a transition from an Express/Node.js backend to FastAPI. The active configuration heavily relies on FastAPI.)*

### Flow Diagrams

#### Request / Response Flow (Valuation)
1.  **User Input:** The user submits vehicle details (Brand, Model, Year, KM, Fuel, Transmission) via the React UI.
2.  **Frontend Routing:** React sends a `POST` request to `/api/valuation/predict` or `/api/valuation/evaluate`.
3.  **Backend Ingestion:** FastAPI receives the payload, normalizes the text (stripping whitespace, lowercasing), and validates data types.
4.  **Data Retrieval:** The backend queries the global Pandas DataFrame (`global_df`) loaded in memory for vehicles matching the Brand and Model.
5.  **Inference Calculation:** 
    - The system calculates a `similarity_score` for all candidates based on matching attributes (e.g., exact model match = +25 pts, year diff = -x pts).
    - It sorts the candidates and calculates a weighted average price (`estimatedPrice`).
6.  **Response Formation:** FastAPI compiles the estimated price, confidence score, and top 5 comparable vehicles into a JSON response.
7.  **UI Rendering:** React parses the JSON and displays the valuation and similar vehicle cards to the user.

#### Data Pipeline Flow
1.  **Scraping:** The admin triggers the scraper via `/api/admin/scraper/start`. A background subprocess runs `scraper.py`.
2.  **Ingestion:** Scraped data is pushed to `/api/admin/scraper/ingest`.
3.  **Storage:** The new data is appended to `cars.xlsx`.
4.  **Cleaning:** The backend triggers a cleaning pipeline (`clean_columns.py`, `clean_main.py`), normalizing columns and updating the primary dataset.
5.  **In-Memory Update:** The global Pandas DataFrame is refreshed to serve new predictions.

### Folder Organization Strategy
The repository is structured by domain:
- `client/`: Contains all frontend assets, React components, pages, and CSS.
- `server/`: Contains the FastAPI application, routing logic, and data manipulation scripts.
- `cars_model/`: Contains machine learning models (`.pkl`), Jupyter notebooks (implied by data structures), training scripts, and serialized dataset versions (`.json`, `.csv`).
- `scraper/`: Contains the autonomous web scraping engine, cleaning rules, and scheduling configurations.
- `data/`: The central repository for Excel files and the SQLite database.

### Boot Process and Lifecycle
The application lifecycle is orchestrated via batch scripts (`setup_and_run.bat` and `run_server.bat`):
1.  **Environment Activation:** The script activates the Python virtual environment (`.venv\Scripts\activate.bat`).
2.  **Backend Startup:** It launches the FastAPI server using `uvicorn main:app --reload --port 8000`.
    - *Initialization:* Upon startup, `main.py` loads `data.csv` into a global Pandas DataFrame (`global_df`), loads model registries, and configures the SQLite connection.
3.  **Health Check:** A loop (`curl -s http://localhost:8000/api/health`) polls the backend until it returns a `200 OK` status, ensuring data is fully loaded into memory.
4.  **Frontend Startup:** Once the backend is healthy, the script launches the React development server (`npm start` in the `client/` directory).
5.  **Runtime:** The backend remains in a persistent state, holding the main dataset in RAM for sub-second query responses, while the frontend proxies API requests to port `8000`.
