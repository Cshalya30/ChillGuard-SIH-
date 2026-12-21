# ChillGuard
### Intelligent Cold-Chain Monitoring & Compliance Platform

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**ChillGuard** is an intelligent cold-chain monitoring and compliance platform designed to improve the visibility, reliability and traceability of temperature-sensitive shipments.

The platform combines real-time shipment monitoring, temperature telemetry, predictive risk assessment, automated alerts, analytics and digital custody records into a unified dashboard.

It is designed around a critical logistics problem: maintaining the integrity of temperature-sensitive products throughout transportation and storage.

---

## Overview

Cold-chain logistics requires continuous monitoring of environmental conditions to prevent product degradation, financial losses and regulatory non-compliance.

Traditional monitoring approaches can make it difficult to identify temperature excursions early, track shipment conditions centrally and maintain reliable records throughout the delivery process.

ChillGuard addresses these challenges through an integrated monitoring platform that provides:

- Live shipment and environmental monitoring.
- Temperature excursion detection.
- Risk assessment and breach prediction.
- Shipment tracking and status management.
- Automated alert generation and acknowledgement.
- Compliance monitoring and audit records.
- Analytics for shipment performance and temperature trends.
- Digital chain-of-custody documentation.

---

## Key Features

### 1. Real-Time Shipment Monitoring
Monitor shipment conditions through incoming telemetry readings and a centralized dashboard.

- Shipment temperature readings.
- Shipment status tracking.
- Historical telemetry records.
- Real-time communication through Socket.IO.

### 2. Intelligent Risk Assessment
Evaluate shipment conditions to identify potential temperature-related risks.

- Temperature threshold monitoring.
- Environmental trend analysis.
- Door-open condition consideration.
- Product sensitivity considerations.
- Risk scoring and breach classification.

### 3. Predictive Temperature Analysis
Estimate potential future temperature behaviour using historical readings and forecasting logic.

The ML service includes temperature trajectory forecasting and breach-risk assessment, helping identify potentially problematic shipment conditions.

### 4. Automated Alert Management
Identify and manage shipment-related events.

- Temperature excursion alerts.
- Active alert monitoring.
- Alert acknowledgement.
- Centralized alert tracking.

### 5. Compliance & Traceability
Support shipment accountability through compliance-related records.

- MKT compliance information.
- Digital chain-of-custody records.
- Shipment audit logs.
- PDF compliance report generation.

### 6. Analytics Dashboard
Provide an overview of cold-chain operations through aggregated shipment information.

- Operational summary.
- Operator analytics.
- Route analytics.
- Temperature trend analysis.

---

## System Architecture

ChillGuard follows a modular architecture consisting of a frontend dashboard, backend API, database, Python-based ML service and telemetry simulator.

```mermaid
flowchart TD
    A[Telemetry Simulator / Sensors] --> B[Node.js Backend API]

    B --> C[SQLite Database]
    B --> D[Python ML Service]
    B --> E[Socket.IO Events]

    D --> F[Risk Assessment]
    D --> G[Temperature Forecasting]

    E --> H[React Dashboard]
    C --> B
    F --> B
    G --> B

    H --> I[Shipment Monitoring]
    H --> J[Alerts & Analytics]
    H --> K[Compliance & Reports]
```

### Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Vite | Dashboard and user interface |
| Styling | Tailwind CSS | Interface styling |
| State Management | Zustand | Frontend state management |
| Backend | Node.js, Express, TypeScript | API and application logic |
| Database | SQLite | Shipment and telemetry storage |
| Real-Time Communication | Socket.IO | Live event communication |
| ML Service | Python, FastAPI | Risk assessment and forecasting |
| Data Processing | NumPy, Pandas, Scikit-learn | Numerical and analytical processing |
| Reporting | ReportLab | PDF report generation |
| Visualization | Recharts, Leaflet | Charts and geographical visualization |

---

## Technology Stack

### Frontend
- React 18
- TypeScript
- Vite
- Tailwind CSS
- Zustand
- React Router
- Recharts
- Leaflet
- Socket.IO Client

### Backend
- Node.js
- Express.js
- TypeScript
- SQLite
- Better-SQLite3
- Socket.IO
- Helmet
- Express Rate Limit

### Machine Learning & Data Processing
- Python
- FastAPI
- NumPy
- Pandas
- Scikit-learn
- ReportLab

---

## Project Structure

```text
ChillGuard/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── db/
│   │   └── server.ts
│   └── package.json
│
├── ml_service/
│   ├── models/
│   │   ├── breach_classifier.py
│   │   └── trajectory_forecaster.py
│   ├── requirements.txt
│   └── ...
│
├── generator/
│   └── ...
│
└── README.md
```

*The structure above highlights the major application modules. Individual directories may contain additional implementation files.*

---

## Getting Started

### Prerequisites

Install the following before setting up the project:

- Node.js and npm
- Python 3.10 or later
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Cshalya30/ChillGuard-SIH-.git

cd ChillGuard-SIH-
```

### 2. Configure the Backend

Navigate to the backend directory:

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=5000
FRONTEND_URL=http://localhost:5173
ML_SERVICE_URL=http://127.0.0.1:8000
```

Start the backend development server:

```bash
npm run dev
```

The backend is configured to run on:

`http://localhost:5000`

### 3. Configure the ML Service

Open another terminal:

```bash
cd ml_service
```

Create and activate a Python virtual environment.

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI service:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The ML service is configured to run on:

`http://127.0.0.1:8000`

### 4. Configure the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Start the frontend development server:

```bash
npm run dev
```

The Vite development server is configured for:

`http://localhost:5173`

### 5. Access the Application

Once the frontend and backend are running, open:

`http://localhost:5173`

Keep the backend and ML service running in their respective terminals while using the application.

---

## API Overview

The backend exposes REST API endpoints under:

`/api/v1`

| Module | Method | Endpoint | Description |
|---|---|---|---|
| Health | GET | `/health` | Backend health check |
| Shipments | GET | `/shipments` | Retrieve shipments |
| Shipments | GET | `/shipments/:id` | Retrieve shipment details |
| Shipments | POST | `/shipments` | Create shipment |
| Shipments | PATCH | `/shipments/:id/status` | Update shipment status |
| Readings | POST | `/readings` | Submit telemetry reading |
| Readings | GET | `/shipments/:id/readings` | Retrieve shipment readings |
| Alerts | GET | `/alerts` | Retrieve alerts |
| Alerts | GET | `/alerts/active/count` | Retrieve active alert count |
| Alerts | PATCH | `/alerts/:id/acknowledge` | Acknowledge an alert |
| Compliance | GET | `/compliance/:shipment_id/mkt` | Retrieve MKT compliance information |
| Compliance | GET | `/compliance/:shipment_id/audit-log` | Retrieve audit records |
| Compliance | POST | `/compliance/:shipment_id/custody` | Record custody information |
| Compliance | GET | `/compliance/:shipment_id/report` | Generate compliance report |
| Analytics | GET | `/analytics/summary` | Operational summary |
| Analytics | GET | `/analytics/operators` | Operator analytics |
| Analytics | GET | `/analytics/routes` | Route analytics |
| Analytics | GET | `/analytics/temperature-trends` | Temperature trend information |

---

## Machine Learning Components

ChillGuard includes a Python-based service for temperature risk assessment and trajectory forecasting.

### Breach Classifier

The breach classifier evaluates shipment conditions using relevant environmental and shipment parameters.

Its assessment logic considers factors such as:

- Temperature thresholds.
- Recent temperature behaviour.
- Door-open conditions.
- Product sensitivity.
- Overall shipment risk.

### Trajectory Forecaster

The trajectory forecaster estimates future temperature behaviour using historical readings and mathematical forecasting logic.

The implementation combines polynomial extrapolation with ambient thermal decay considerations.

**Important:** These components represent an implemented analytical and predictive prototype. Their outputs should not be treated as independently validated predictions or certified cold-chain compliance decisions.

---

## Data & Demo Environment

ChillGuard includes a demonstration data environment for testing shipment monitoring, telemetry processing and dashboard functionality.

**Important development consideration:**

The current backend seed routine clears and repopulates shipment, reading, alert, custody and compliance tables when the backend starts.

This behaviour is intended for disposable demonstration data.

Do not use the current configuration with real shipment records or production data. Review and modify the database initialization process before deploying the application in a persistent environment.

---

## Security & Reliability Considerations

The backend incorporates security-related middleware and request protection mechanisms, including:

- Helmet security headers.
- Express rate limiting.
- Environment-based configuration.
- Separated frontend, backend and ML service components.

Additional work would be required before production deployment, including authentication and authorization, persistent database management, secure secret handling, monitoring, automated testing and deployment hardening.

---

## Future Development

Potential directions for extending ChillGuard include:

- Integration with physical IoT temperature sensors.
- GPS-based live shipment tracking.
- Improved forecasting models trained on real-world telemetry datasets.
- More advanced anomaly detection.
- Role-based access control.
- Cloud-based database infrastructure.
- Automated notifications through email or messaging services.
- Containerized deployment using Docker.
- Automated testing and CI/CD pipelines.
- Enhanced shipment reporting and operational analytics.

---

## Project Objective

ChillGuard explores how software engineering, real-time data processing, predictive analytics and connected monitoring systems can work together to improve cold-chain logistics.

The project brings together multiple engineering disciplines in a single application, with an emphasis on shipment visibility, temperature integrity, traceability and operational decision support.

---

**Built as a Smart India Hackathon project.**

*ChillGuard | Intelligent Cold-Chain Monitoring & Compliance*
