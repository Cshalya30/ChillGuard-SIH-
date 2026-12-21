# ChillGuard | API Reference

## 1. Overview

ChillGuard exposes a RESTful API for managing cold-chain shipments, processing telemetry, handling alerts, maintaining compliance records and retrieving operational analytics.

The backend is built using Node.js, Express and TypeScript.

### Base URL

```text
http://localhost:5000/api/v1
```

### Communication

- Protocol: HTTP
- Data format: JSON
- Real-time communication: Socket.IO
- API version: v1

---

## 2. Endpoint Summary

| Module | Method | Endpoint | Description |
|---|---|---|---|
| Health | GET | `/health` | Check backend availability |
| Shipments | GET | `/shipments` | Retrieve shipments |
| Shipments | GET | `/shipments/:id` | Retrieve a specific shipment |
| Shipments | POST | `/shipments` | Create a shipment |
| Shipments | PATCH | `/shipments/:id/status` | Update shipment status |
| Readings | POST | `/readings` | Submit telemetry |
| Readings | GET | `/shipments/:id/readings` | Retrieve shipment readings |
| Alerts | GET | `/alerts` | Retrieve alerts |
| Alerts | GET | `/alerts/active/count` | Retrieve active alert count |
| Alerts | PATCH | `/alerts/:id/acknowledge` | Acknowledge an alert |
| Compliance | GET | `/compliance/:shipment_id/mkt` | Retrieve MKT information |
| Compliance | GET | `/compliance/:shipment_id/audit-log` | Retrieve audit history |
| Compliance | POST | `/compliance/:shipment_id/custody` | Record custody information |
| Compliance | GET | `/compliance/:shipment_id/report` | Generate compliance report |
| Analytics | GET | `/analytics/summary` | Retrieve operational summary |
| Analytics | GET | `/analytics/operators` | Retrieve operator analytics |
| Analytics | GET | `/analytics/routes` | Retrieve route analytics |
| Analytics | GET | `/analytics/temperature-trends` | Retrieve temperature trends |

---

# 3. Health

### Check Backend Health

```http
GET /api/v1/health
```

Checks whether the backend service is responding.

**Response:** Returns the backend health information.

---

# 4. Shipment Management

### Retrieve All Shipments

```http
GET /api/v1/shipments
```

Retrieves available shipment records.

### Retrieve a Specific Shipment

```http
GET /api/v1/shipments/:id
```

**Path parameter:**

| Parameter | Description |
|---|---|
| id | Shipment identifier |

### Create a Shipment

```http
POST /api/v1/shipments
Content-Type: application/json
```

Creates a new shipment record.

**Request body:** Depends on the shipment schema implemented by the backend.

### Update Shipment Status

```http
PATCH /api/v1/shipments/:id/status
Content-Type: application/json
```

Updates the status associated with a shipment.

**Path parameter:**

| Parameter | Description |
|---|---|
| id | Shipment identifier |

**Request body:** Contains the updated shipment status.

---

# 5. Telemetry & Readings

### Submit a Telemetry Reading

```http
POST /api/v1/readings
Content-Type: application/json
```

Submits a temperature reading for processing by the backend.

**Request body:** Contains shipment identification and telemetry information as required by the implemented reading schema.

### Retrieve Shipment Readings

```http
GET /api/v1/shipments/:id/readings
```

Retrieves recorded telemetry readings associated with a shipment.

**Path parameter:**

| Parameter | Description |
|---|---|
| id | Shipment identifier |

---

# 6. Alert Management

### Retrieve Alerts

```http
GET /api/v1/alerts
```

Retrieves available shipment alerts.

### Retrieve Active Alert Count

```http
GET /api/v1/alerts/active/count
```

Returns the count of active alerts.

### Acknowledge an Alert

```http
PATCH /api/v1/alerts/:id/acknowledge
```

Marks an alert as acknowledged.

**Path parameter:**

| Parameter | Description |
|---|---|
| id | Alert identifier |

---

# 7. Compliance & Traceability

### Retrieve MKT Information

```http
GET /api/v1/compliance/:shipment_id/mkt
```

Retrieves Mean Kinetic Temperature-related compliance information for a shipment.

MKT is a temperature metric used in certain temperature-sensitive product storage and transportation contexts.

### Retrieve Audit Log

```http
GET /api/v1/compliance/:shipment_id/audit-log
```

Retrieves available audit records associated with a shipment.

### Record Chain of Custody

```http
POST /api/v1/compliance/:shipment_id/custody
Content-Type: application/json
```

Creates a custody-related record for a shipment.

**Path parameter:**

| Parameter | Description |
|---|---|
| shipment_id | Shipment identifier |

### Generate Compliance Report

```http
GET /api/v1/compliance/:shipment_id/report
```

Generates a PDF compliance report for the specified shipment.

---

# 8. Analytics

### Operational Summary

```http
GET /api/v1/analytics/summary
```

Retrieves aggregated operational information.

### Operator Analytics

```http
GET /api/v1/analytics/operators
```

Retrieves operator-related analytical information.

### Route Analytics

```http
GET /api/v1/analytics/routes
```

Retrieves route-related analytical information.

### Temperature Trends

```http
GET /api/v1/analytics/temperature-trends
```

Retrieves temperature trend information for analytical visualization.

---

# 9. Real-Time Communication

ChillGuard incorporates Socket.IO for real-time communication between the backend and frontend.

The real-time layer complements REST API requests by allowing the frontend to receive application events.

The exact event names and payload structures should be referenced from the backend implementation.

---

# 10. Error Handling

API requests may fail due to invalid input, missing resources, unavailable services or internal processing errors.

Common HTTP status categories include:

| Status Code | Meaning |
|---|---|
| 200 | Request successful |
| 201 | Resource created |
| 400 | Invalid request |
| 404 | Resource not found |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Service unavailable |

Actual status codes depend on the endpoint implementation.

---

# 11. API Testing

Endpoints can be tested using tools such as:

- Postman
- Insomnia
- cURL
- Browser developer tools

Example health check:

```bash
curl http://localhost:5000/api/v1/health
```

Example shipment retrieval:

```bash
curl http://localhost:5000/api/v1/shipments
```

Example alert retrieval:

```bash
curl http://localhost:5000/api/v1/alerts
```

---

# 12. Development Notes

- All application endpoints use the `/api/v1` namespace.
- The backend acts as the primary interface between the frontend, database and analytical service.
- Shipment and telemetry operations are handled through dedicated backend modules.
- Socket.IO provides complementary real-time communication.
- Request rate limiting and security-related middleware are incorporated into the backend.

For implementation details, refer to [`ARCHITECTURE.md`](./ARCHITECTURE.md).

---

**Project:** ChillGuard  
**API Version:** v1  
**Backend:** Node.js / Express / TypeScript
