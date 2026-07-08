# Enterprise Project Audit: Project Statistics & Diagrams

This document provides a quantitative overview of the Vehicle Valuation System, followed by high-level architectural diagrams illustrating system interactions and data flows.

---

## 1. Project Statistics

*Note: These are approximations based on the directory structure analysis and file meta-data.*

### Structural Metrics
- **Total Folders:** ~35
- **Total Files:** ~150+
- **Estimated Lines of Code (LOC):** ~15,000 - 20,000 (Excluding dependencies like `node_modules` and `.venv`).
  - *Largest File:* `server/main.py` (3,337 lines)
  - *Smallest File:* `server/requirements.txt` (4 lines)

### Component Metrics
- **Programming Languages:**
  - Python: ~55%
  - JavaScript / JSX: ~30%
  - HTML/CSS: ~15%
- **Number of APIs (Endpoints):** ~15 (FastAPI routes including `/api/valuation/predict`, `/api/recommendations`, `/api/admin/scraper/*`)
- **Number of Database Tables:** 1 primary table (`all_cars`) inside `cars.db` (SQLite).
- **Number of AI Models / Serialized Datasets:** 3+ (`new_cars_model.pkl`, `used_cars_model.pkl`, `model.pkl`)
- **Schedulers / Background Jobs:** 1 core scraper subprocess triggered via API, configurable via `scraper_schedules.json`.

---

## 2. Architecture Diagrams

### A. System Architecture

```mermaid
graph TD
    subgraph Client [Client-Side (React SPA)]
        UI[User Interface]
        Charts[Data Visualizations]
        Admin[Admin Dashboard]
    end

    subgraph Server [Backend Server (FastAPI on Uvicorn)]
        API[REST API Router]
        Logic[Inference & Business Logic]
        AdminAPI[Admin Scraper Controller]
    end

    subgraph Scraper [Autonomous Scraping Engine]
        Bot[Scraper Subprocess]
        Cleaner[Data Cleaner]
    end

    subgraph DataStore [Data & Storage Layer]
        SQLite[(cars.db SQLite)]
        CSVs[(Excel / CSV Flat Files)]
        Models[[Pre-trained .pkl Models]]
    end

    %% Connections
    UI -- "JSON Requests (Port 8000)" --> API
    Charts -- "JSON Requests" --> API
    Admin -- "Commands" --> AdminAPI

    API --> Logic
    Logic -- "Reads Data/Models" --> DataStore
    
    AdminAPI -- "Spawns Subprocess" --> Bot
    Bot --> Cleaner
    Cleaner -- "Appends Data" --> CSVs
    CSVs -- "ETL Synced" --> SQLite
```

### B. Valuation Request Flow

```mermaid
sequenceDiagram
    participant User
    participant React UI
    participant FastAPI (main.py)
    participant Pandas Engine
    
    User->>React UI: Enters Car Details (Brand, Model, Year, KM)
    React UI->>FastAPI (main.py): POST /api/valuation/predict
    FastAPI (main.py)->>FastAPI (main.py): Normalize Text & Validate Input
    FastAPI (main.py)->>Pandas Engine: Query Global DataFrame Candidates
    Pandas Engine-->>FastAPI (main.py): Return Candidates DataFrame
    FastAPI (main.py)->>FastAPI (main.py): Compute Similarity Scores
    FastAPI (main.py)->>FastAPI (main.py): Calculate Weighted Average & Confidence
    FastAPI (main.py)-->>React UI: Return JSON (Estimated Price, Comparables)
    React UI-->>User: Display Valuation & Similar Cars
```

### C. Automated Data Pipeline Flow

```mermaid
graph LR
    subgraph External
        Web[Hatla2ee / Car Marketplaces]
    end

    subgraph Scraper Engine
        Spider[scraper.py]
        Queue[scraper_state.json]
        Formatter[cleaner.py]
    end

    subgraph Storage
        XLSX[(cars.xlsx)]
        DB[(cars.db)]
    end

    subgraph Backend
        PipelineRoute[clean_main.py]
        Memory[Global Pandas DataFrame]
    end

    Web -- HTML Parsing --> Spider
    Spider -- Tracks Progress --> Queue
    Spider -- Raw JSON --> Formatter
    Formatter -- Appends Clean Rows --> XLSX
    XLSX -- Migrated --> DB
    XLSX -- Auto-Reload --> Memory
```

### D. Folder Architecture

```mermaid
graph TD
    Root[/Project Root/] --> Client[/client (React Frontend)/]
    Root --> Server[/server (FastAPI Backend)/]
    Root --> CarsModel[/cars_model (ML & Data)/]
    Root --> ScraperFolder[/scraper (ETL Pipeline)/]
    Root --> DataFolder[/data (Global Storage)/]
    
    Server --> MainPy[main.py]
    Server --> Reqs[requirements.txt]
    
    CarsModel --> DB[(cars.db)]
    CarsModel --> Models[[.pkl Models]]
    
    ScraperFolder --> BotPy[scraper.py]
    ScraperFolder --> Schedules[scraper_schedules.json]
```
