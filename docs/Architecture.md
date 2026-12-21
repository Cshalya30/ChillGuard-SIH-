# ChillGuard | System Architecture

## 1. Introduction

ChillGuard is a modular cold-chain monitoring and compliance platform designed to monitor temperature-sensitive shipments, identify potential environmental risks and maintain shipment traceability.

The system combines a web-based dashboard, REST API backend, relational database, Python analytical service and telemetry simulation environment.

Its architecture separates presentation, application logic, data persistence and analytical processing to make individual components easier to understand, maintain and extend.

---

## 2. High-Level Architecture

The application consists of five primary components:

1. **Frontend:** Provides the operational dashboard and visualization interface.
2. **Backend:** Handles application logic, API requests, shipment management and event communication.
3. **Database:** Stores shipment information, telemetry readings, alerts and compliance records.
4. **ML Service:** Performs analytical risk assessment and temperature trajectory forecasting.
5. **Telemetry Generator:** Simulates incoming shipment sensor readings for development and demonstration.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Input["Data Sources"]
        SENSOR["Telemetry Simulator / Sensors"]
    end

    subgraph Application["Application Layer"]
        API["Node.js + Express Backend"]
        SOCKET["Socket.IO Event Layer"]
    end

    subgraph Processing["Analytical Layer"]
        ML["Python FastAPI Service"]
        CLASSIFIER["Breach Risk Classifier"]
        FORECAST["Temperature Trajectory Forecaster"]
    end

    subgraph Storage["Data Layer"]
        DB[("SQLite Database")]
    end

    subgraph Presentation["Presentation Layer"]
        UI["React + TypeScript Dashboard"]
        SHIPMENT["Shipment Monitoring"]
        ALERT["Alert Management"]
        ANALYTICS["Analytics"]
        COMPLIANCE["Compliance & Reporting"]
    end

    SENSOR --> API
    API <--> DB
    API <--> ML
    ML --> CLASSIFIER
    ML --> FORECAST
    API --> SOCKET
    SOCKET --> UI

    UI --> SHIPMENT
    UI --> ALERT
    UI --> ANALYTICS
    UI --> COMPLIANCE
```

---

## 3. Component Architecture

### 3.1 Frontend

**Technology:** React, TypeScript, Vite, Tailwind CSS

The frontend provides the primary interface through which users interact with the platform.

Its responsibilities include:

- Displaying shipment information.
- Presenting temperature readings and trends.
- Showing active alerts and shipment risks.
- Visualizing operational analytics.
- Presenting compliance information.
- Communicating with backend services.
- Receiving real-time events through Socket.IO.

#### Key Technologies

| Technology | Purpose |
|---|---|
| React | Component-based user interface |
| TypeScript | Static typing |
| Vite | Development and build tooling |
| Tailwind CSS | Interface styling |
| Zustand | State management |
| React Router | Application navigation |
| Recharts | Data visualization |
| Leaflet | Geographical visualization |
| Socket.IO Client | Real-time communication |

The frontend communicates with the backend through HTTP requests and Socket.IO connections.

### 3.2 Backend

**Technology:** Node.js, Express.js, TypeScript

The backend acts as the central application layer.

It manages incoming requests, coordinates database operations, communicates with the analytical service and exposes application functionality through REST API endpoints.

#### Primary Responsibilities

- Shipment creation and retrieval.
- Shipment status management.
- Telemetry ingestion.
- Alert management.
- Compliance record management.
- Analytics aggregation.
- PDF report generation.
- Real-time event communication.
- ML service integration.

#### Backend Modules

| Module | Responsibility |
|---|---|
| Shipments | Shipment lifecycle and information |
| Readings | Temperature telemetry processing |
| Alerts | Alert retrieval and acknowledgement |
| Compliance | MKT information, custody and audit records |
| Analytics | Operational and temperature statistics |
| Services | Shared application and integration logic |
| Database | SQLite initialization and data access |

The backend exposes its API under the `/api/v1` namespace.

### 3.3 Database

**Technology:** SQLite with Better-SQLite3

SQLite provides local relational data persistence.

The database supports the application's core operational information, including:

- Shipment records.
- Temperature readings.
- Alert records.
- Chain-of-custody information.
- Compliance records.

The backend interacts with the database through its database access layer.

**Development consideration:** The current seed routine clears and repopulates several operational tables during backend startup. This is intended for demonstration environments and must be redesigned before persistent production use.

### 3.4 Machine Learning Service

**Technology:** Python, FastAPI, NumPy, Pandas, Scikit-learn

The analytical service operates separately from the Node.js backend.

This separation allows Python-based numerical processing and forecasting functionality to be integrated without placing the analytical implementation directly inside the main application server.

The service contains two principal analytical components.

#### A. Breach Classifier

File: `ml_service/models/breach_classifier.py`

The breach classifier evaluates shipment conditions and estimates temperature-related risk.

Relevant factors include:

- Temperature thresholds.
- Recent temperature behaviour.
- Door-open conditions.
- Product sensitivity.

The implementation uses heuristic risk assessment logic.

Its output is intended to support operational awareness rather than serve as a certified or independently validated prediction.

#### B. Trajectory Forecaster

File: `ml_service/models/trajectory_forecaster.py`

The trajectory forecaster estimates potential future temperature behaviour.

Its implementation combines:

- Historical temperature observations.
- Quadratic polynomial extrapolation.
- Ambient thermal decay considerations.

The resulting estimates can help illustrate potential temperature changes and identify shipments that may require attention.

**Model limitation:** Forecasting accuracy depends on the quality and availability of historical observations and environmental assumptions. The current implementation should be treated as a prototype rather than a production-validated forecasting system.

---

## 4. Data Flow

### 4.1 Telemetry Ingestion

The telemetry ingestion process begins with incoming temperature readings.

1. A telemetry simulator or connected sensor produces shipment readings.
2. The reading is submitted to the backend.
3. The backend processes the incoming telemetry.
4. Relevant information is stored in the database.
5. Shipment monitoring and risk-related functionality can use the recorded observations.
6. The application can communicate relevant updates through its real-time event layer.

```mermaid
sequenceDiagram
    participant S as Sensor / Simulator
    participant B as Backend API
    participant D as SQLite Database
    participant M as ML Service
    participant U as Dashboard

    S->>B: Submit telemetry reading
    B->>D: Store reading
    B->>M: Request analytical assessment
    M-->>B: Return analytical result
    B->>D: Persist applicable application updates
    B-->>U: Publish real-time event
    U->>U: Update monitoring interface
```

*The diagram illustrates the intended component interaction. The exact invocation and persistence sequence depends on the implemented backend service flow.*

### 4.2 Risk Assessment

Risk assessment involves evaluating shipment conditions against relevant environmental parameters.

The analytical service considers factors such as temperature behaviour, shipment sensitivity and other available conditions.

The resulting assessment can support the identification of potentially unsafe shipment conditions.

### 4.3 Alert Management

Alerts provide a centralized mechanism for identifying and managing operational events.

The backend exposes endpoints to:

- Retrieve alerts.
- Retrieve active alert counts.
- Acknowledge individual alerts.

Alert records are maintained through the application's database layer.

### 4.4 Compliance and Traceability

The compliance module provides functionality for maintaining shipment-related records.

It supports:

- MKT compliance information.
- Audit-log retrieval.
- Chain-of-custody entries.
- PDF compliance report generation.

These features provide a foundation for shipment traceability and operational documentation.

### 4.5 Analytics

The analytics module aggregates operational information for dashboard presentation.

Available analytical categories include:

- Operational summaries.
- Operator performance information.
- Route analytics.
- Temperature trends.

---

## 5. API Architecture

All application endpoints are exposed under:

`/api/v1`

The API is divided into functional modules.

| Module | Base Path |
|---|---|
| Health | `/api/v1/health` |
| Shipments | `/api/v1/shipments` |
| Readings | `/api/v1/readings` |
| Alerts | `/api/v1/alerts` |
| Compliance | `/api/v1/compliance` |
| Analytics | `/api/v1/analytics` |

The backend uses HTTP methods according to the operation being performed:

- `GET` for retrieving information.
- `POST` for creating records or submitting information.
- `PATCH` for modifying existing resources.

Detailed endpoint information is documented in `API.md`.

---

## 6. Real-Time Communication

**Technology:** Socket.IO

ChillGuard incorporates Socket.IO for real-time communication between the backend and frontend.

This enables the application to communicate operational updates without depending entirely on repeated manual page refreshes.

The real-time communication layer is separated from the REST API functionality.

This separation supports two complementary communication patterns:

| Communication Method | Purpose |
|---|---|
| REST API | Structured requests and responses |
| Socket.IO | Real-time event communication |

---

## 7. Security Considerations

The backend incorporates several security-related middleware components.

| Component | Purpose |
|---|---|
| Helmet | Security-related HTTP headers |
| Express Rate Limit | Request rate limiting |
| Environment Variables | Configuration separation |

These mechanisms provide a basic security foundation.

Further work is required before production deployment, including:

- Authentication and authorization.
- Role-based access control.
- Secure credential management.
- Input validation and sanitization.
- Production-grade database configuration.
- Secure communication between services.
- Logging and monitoring.
- Automated security testing.

---

## 8. Deployment Considerations

The current development architecture uses separate local services.

| Service | Default Address |
|---|---|
| Frontend | `http://localhost:5173` |
| Backend | `http://localhost:5000` |
| ML Service | `http://127.0.0.1:8000` |

The backend uses environment-based configuration to identify the frontend origin and analytical service address.

For a production deployment, the following improvements would be appropriate:

1. Containerize the application components.
2. Introduce persistent production database infrastructure.
3. Configure centralized logging.
4. Implement authentication and authorization.
5. Add health monitoring for dependent services.
6. Introduce automated build and deployment pipelines.
7. Separate demonstration data from operational data.

---

## 9. Current Limitations

ChillGuard is an engineering prototype and demonstration platform.

Its current limitations include:

- Demonstration telemetry may be simulated rather than collected from physical sensors.
- Risk assessment logic requires validation against real shipment datasets.
- Temperature forecasting requires further evaluation using historical operational data.
- The current SQLite seed routine is unsuitable for persistent production records.
- Production authentication and access-control mechanisms require further development.
- Sensor hardware integration and deployment infrastructure require additional work.

These limitations define important areas for future development rather than capabilities that should be assumed to exist already.

---

## 10. Future Architecture Improvements

Potential architectural improvements include:

| Area | Proposed Improvement |
|---|---|
| IoT Integration | Direct integration with physical temperature sensors |
| Data Infrastructure | Migration to a production database |
| Forecasting | Training and validating models on real-world datasets |
| Event Processing | More advanced asynchronous event handling |
| Notifications | Email and messaging integrations |
| Security | Authentication and role-based authorization |
| Deployment | Docker-based service deployment |
| Monitoring | Centralized logs and application metrics |
| Reliability | Automated testing and CI/CD |

---

## 11. Engineering Summary

ChillGuard demonstrates the integration of multiple software and analytical components into a unified cold-chain monitoring platform.

Its architecture combines:

- A React-based operational interface.
- A modular Node.js backend.
- Relational data persistence.
- Python-based analytical processing.
- Real-time communication.
- Shipment compliance and traceability functionality.

The modular design provides a foundation for extending the system towards physical IoT integration, improved predictive analytics and production-grade cold-chain monitoring.

---

**Project:** ChillGuard  
**Category:** Cold-Chain Monitoring / IoT / Predictive Analytics  
**Development:** Smart India Hackathon
