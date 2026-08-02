# Dublin Bikes — Real-Time Station & Route Planning App

A full-stack web application for Dublin Bikes users, providing real-time station availability, intelligent route planning, and machine learning-powered bike availability predictions.

**🌐 Live Demo:** [https://bikes.yuhanwang.dev](https://bikes.yuhanwang.dev)

---

## ✨ Features

- **Real-Time Station Map** — Live bike and stand availability across all Dublin Bikes stations, colour-coded and updated every 5 minutes
- **Smart Route Planner** — Three-leg journey planner (walk → cycle → walk) powered by Google Routes API, with time and distance estimates for each leg
- **ML Availability Predictions** — Random Forest model predicts bike availability 30 minutes ahead at any station, with a confidence rating
- **Weather Integration** — Current conditions and 24-hour hourly forecast from OpenWeather API
- **Nearest Stations** — Automatically surfaces the closest stations to your current location via "Localise Me"

---

## 🛠 Tech Stack

| Layer            | Technology                                      |
| ---------------- | ----------------------------------------------- |
| Frontend         | React + Vite, Google Maps JavaScript API        |
| Backend          | Python Flask, Gunicorn, SQLAlchemy ORM          |
| Machine Learning | Scikit-learn (Random Forest), Pandas            |
| Database         | Self-hosted MySQL                               |
| Deployment       | Hetzner VPS, Docker Compose, Traefik (auto TLS) |
| Data Collection  | Python scrapers (JCDecaux API, OpenWeather API) |
| Testing          | pytest, unittest.mock (93% coverage)            |

*Originally deployed on AWS EC2 with Amazon RDS and Nginx — see [Architecture Decision #8](#8-migrating-from-aws-ec2-to-a-self-hosted-vps) for the migration.*

---

## 🏗 Architecture

```
End User
    ↓ HTTPS (bikes.yuhanwang.dev)
Traefik Reverse Proxy (auto TLS via Let's Encrypt)
    ↓
Hetzner VPS — Docker Compose Internal Network
    ├── Frontend Container    (Nginx, static files + /api reverse proxy, no SSL — handled by Traefik)
    ├── Flask Backend         (REST API + ML inference, port 5000 internal only)
    ├── Bikes Scraper Bot     (JCDecaux API, every 5 mins)
    └── Weather Scraper Bot   (OpenWeather API, every hour)
            ↓
    Self-hosted MySQL
    ├── Active DB             (7-day rolling window, live API queries)
    └── Archive DB            (2-month dataset, offline ML training)
```

*This diagram reflects the current deployment on Hetzner. For the original AWS EC2 + RDS setup this project ran under during the course, see [Architecture Decision #8](#8-migrating-from-aws-ec2-to-a-self-hosted-vps).*

---

## 📁 Project Structure

```
Dublin-Bikes-Project/
├── frontend/                        # React + Vite SPA
│   ├── src/
│   │   ├── pages/                   # MapView, StationList, RoutePlanning, Dashboard
│   │   ├── api/                     # stationService.js, routePlanningService.js
│   │   └── App.jsx
│   └── nginx.conf                   # Nginx config (static files + /api reverse proxy)
├── flask_app/                       # Flask backend
│   ├── routes/                      # station_routes, weather_routes, route_planning
│   └── ml/                          # train_model.py, feature_engineering.py
├── data_scripts/
│   └── automation/
│       ├── 2_scraper_bikes.py       # JCDecaux scraper (every 5 mins)
│       └── 3_scraper_weather.py     # OpenWeather scraper (every hour)
├── common/
│   ├── models.py                    # SQLAlchemy ORM models
│   ├── database.py                  # Singleton connection pool
│   ├── api_response.py              # Standardised JSON response wrapper
│   └── extensions.py               # Flask-Caching setup
├── tests/
│   ├── smoke/
│   │   ├── test_smoke.py            # System-level connectivity tests
│   │   └── test_predict.py          # Post-deployment verification script
│   └── unit/                        # Unit tests (93% coverage)
├── docker-compose.yml
├── Dockerfile
└── dbinfo.py                        # ⚠️ NOT in repo — see Configuration
```

---

## ⚙️ Configuration

This project requires a `dbinfo.py` file containing database credentials and API keys. This file is excluded from the repository for security reasons. Create it in the project root with the following structure:

```python
# Database
URI_ML     = "mysql+pymysql://user:password@your-db-host/active_db"
URI_2DAY   = "mysql+pymysql://user:password@your-db-host/archive_db"
DB_NAME_ML = "active_db"

# JCDecaux
JCKEY        = "your_jcdecaux_api_key"
NAME         = "dublin"
STATIONS_URI = "https://api.jcdecaux.com/vls/v1/stations"

# OpenWeather
WEATHER_KEY = "your_openweather_api_key"
WEATHER_URI = "https://api.openweathermap.org/data/3.0/onecall"
CITY_LAT    = 53.3498
CITY_LNG    = -6.2603

# Google Routes API key
GOOGLE_ROUTES_API_KEY="your_google_routes_api_key"

# Google Maps key
VITE_GOOGLE_MAPS_KEY="your_google_maps_api_key"
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/J-YuhanWang/Dublin-Bikes-Project.git
cd Dublin-Bikes-Project

# Add your credentials (see Configuration above)

# Start all services
docker compose up -d

# View logs
docker compose logs -f
```

The application will be available at `http://localhost`.

---

## 🤖 Machine Learning

The prediction model is a **Random Forest Regressor** trained on two months of historical station availability and weather data.

**Features:** hour of day, day of week, available bikes, station capacity, temperature, humidity, wind speed, rainfall

**Training the model:**

```bash
# From the project root
python flask_app/ml/train_model.py
```

The trained model is saved as `flask_app/ml/model.pkl`.

---

## 🧪 Testing

```bash
# Install test dependencies
pip install pytest pytest-cov

# Run full test suite with coverage
pytest tests/ -v --cov=flask_app --cov-report=term-missing

# Run post-deployment smoke test against live server
python tests/smoke/test_predict.py --url https://bikes.yuhanwang.dev
```

**Coverage summary:**

| Module                   | Coverage |
| ------------------------ | -------- |
| `flask_app/__init__.py`  | 100%     |
| `feature_engineering.py` | 100%     |
| `train_model.py`         | 98%      |
| `station_routes.py`      | 94%      |
| `weather_routes.py`      | 98%      |
| `route_planning.py`      | 84%      |
| **Total**                | **93%**  |

---

## 📡 API Endpoints

| Method | Endpoint                             | Description                           |
| ------ | ------------------------------------ | ------------------------------------- |
| GET    | `/api/stations/live`                 | All stations with latest availability |
| GET    | `/api/stations/static`               | Static station metadata               |
| GET    | `/api/stations/realtime`             | Live data from JCDecaux               |
| GET    | `/api/stations/historical?number=42` | Historical availability for a station |
| GET    | `/api/stations/predict?number=42`    | ML bike availability prediction       |
| GET    | `/api/weather/current`               | Current weather conditions            |
| GET    | `/api/weather/forecast`              | 24-hour hourly forecast               |
| POST   | `/api/routes/plan`                   | Plan a three-leg cycling journey      |

---

## 🏛 Architecture Decisions

### 1) Why dual-database strategy (Active DB + Archive DB)

EC2's 1GB storage was insufficient for two months of historical data, so persistence was offloaded to Amazon RDS. As the archived dataset grew, mixing real-time API queries with full historical table scans caused increasing query latency.

**Decision:** Within the same RDS instance, maintain two separate databases: an Active Database (7-day rolling window) for live API queries, and an Archive Database (2-month dataset) as a read-only ML training set.

**Result:** Real-time query overhead reduced significantly by limiting the active dataset to 7 days; ML training data remains isolated and read-only, ensuring consistency between live data and model inference features.

### 2) Why Flask over Django or FastAPI

Backend responsibilities are clearly scoped: database queries, external API calls, and ML inference. Django's ORM, admin panel, and auth system add unnecessary complexity at this scale. FastAPI was considered but Flask-Caching integration and team familiarity made Flask the practical choice.

### 3) Why Flask-Caching (SimpleCache) over Redis

Redis runs as a separate service process and is designed for distributed, multi-instance architectures where cache needs to be shared across services. As this project is a single-instance monolith, SimpleCache running in-process is sufficient — there is no need for cross-service cache sharing. Flask-Caching's abstraction layer means migrating to Redis in the future requires only a one-line config change.

### 4) Why React + Vite over course-recommended Jinja2

Jinja2 returns a full HTML page on every navigation event. With 115 live station markers updating every 5 minutes, this causes unnecessary server load and poor UX. React SPA triggers only targeted data requests on interaction, keeping the map state without full-page reloads.

### 5) Container resource allocation and why it changed

**Initial allocation:** 0.40 CPU / 200MB per scraper, 0.60 CPU / 500MB for Flask backend.

**Problem discovered:** Loading the Random Forest model into memory at runtime caused the backend to exceed its memory limit under concurrent requests.

**Final allocation:** Scrapers reduced to 0.10 CPU (I/O-bound, not CPU-bound). Backend increased to 0.80 CPU / 700MB to handle ML inference alongside API serving. Swap memory enabled on the host to absorb transient spikes.

### 6) Why `expose` Flask port 5000 instead of `ports`

Using `expose` (not `ports`) restricts Flask to the Docker internal network. Port 5000 is never reachable from outside the host. All public traffic enters only through the reverse proxy on 80/443 — originally Nginx, now Traefik (see Decision #8) — keeping the API layer unexposed.

### 7) Testing strategy: two-layer approach

Unit tests mock all external dependencies (DB, APIs, ML model) — fast, deterministic, environment-independent.

Smoke tests hit the live endpoints on [bikes.yuhanwang.dev](https://bikes.yuhanwang.dev) after each deployment — verifies real connectivity without mocking anything.

Route planning sits at 93% coverage because network fault simulation (timeouts, malformed responses) requires complex mock setups; identified as future work.

### 8) Migrating from AWS EC2 to a self-hosted VPS

After the module was graded, the deployment was migrated to a self-hosted 8GB Hetzner VPS, primarily to move off AWS billing while keeping the project live and maintained.

**What changed:**

- Nginx + Cloudflare replaced with **Traefik**, which handles reverse proxy routing and automatic TLS renewal — this server also hosts other projects, so a shared proxy avoided repeated per-project SSL/port setup
- A single RDS account (schema admin + application user combined) was split into a **setup-only root account** and a **scoped application account**, limited to its own databases
- Amazon RDS replaced with **self-hosted MySQL** on the same VPS

**What stayed the same:** the container resource limits below (0.10 CPU / 200MB per scraper, 0.80 CPU / 700MB for the backend) were kept exactly as they were under the original 1GB constraint, even with 8GB now available. Those numbers were derived from watching real memory use under the ML model's actual footprint, not from an arbitrary ceiling — having more headroom doesn't make the original allocation wrong, so there was no reason to change it without a concrete new bottleneck.

---

## 🐳 Deployment Notes

| Container            | Memory | CPU  | Role                      |
| -------------------- | ------ | ---- | ------------------------- |
| `dublin-bikes-api`   | 700MB  | 0.80 | Flask API + ML inference  |
| `bikes-bot`          | 200MB  | 0.10 | JCDecaux scraper          |
| `weather-bot`        | 200MB  | 0.10 | OpenWeather scraper       |
| `dublin-bikes-front` | 100MB  | —    | Nginx static file serving |

- All containers run with `restart: always` for automatic recovery
- Swap memory enabled on the host for transient spike absorption
- TLS handled by Traefik with automatic Let's Encrypt renewal (see Architecture Decision #8)
- Credentials injected via `dbinfo.py` volume mount, never baked into Docker image
- Flask port 5000 is internal only (`expose`, not `ports`)

---

## 👥 Team

**Group 1 — COMP30830 Software Engineering, UCD 2026**

| Name             | Contribution | Content                                                      |
| ---------------- | ------------ | ------------------------------------------------------------ |
| Youssef Bouarada | 33.33%       | UI/UX mockups design, Weather data scraping (2-day collection), Station API backend (station_routes), Machine learning pipeline (data cleaning, feature engineering, Random Forest training), ML module smoke/unit testing, Frontend AI prediction integration; Scrum master of sprint 1&4; Report writing; Video editing |
| Yangxiaoshi Gao  | 33.33%       | JCDecaux data scraping (2-day collection), Weather API backend (weather_routes), Frontend development (weather panel, station detail panel, Localise Me geolocation), Route planning (backend API integration & frontend UI), Initial deployment; Scrum master of sprint 3 |
| Yuhan Wang       | 33.33%       | Database schema design, Automated data pipeline & containerised scraper deployment, System deployment architecture (AWS EC2, later migrated to self-hosted VPS with Traefik), Docker Compose, SSL, Backend code integration, Smoke/unit testing (station, weather & route planning modules); Scrum master of sprint 2; Report writing |

---

*This repository was forked from the original team submission after grading, to continue maintaining the live deployment independently.*