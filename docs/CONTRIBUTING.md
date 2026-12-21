# Contributing to ChillGuard

Thank you for your interest in contributing to ChillGuard!

ChillGuard is an intelligent cold-chain monitoring and compliance platform combining shipment monitoring, telemetry processing, predictive analytics and operational traceability.

This document outlines the development workflow and contribution guidelines for improving the project.

---

## 1. Project Overview

ChillGuard consists of several interconnected components:

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Backend | Node.js, Express, TypeScript |
| Database | SQLite |
| ML Service | Python, FastAPI |
| Real-Time Communication | Socket.IO |
| Data Visualization | Recharts, Leaflet |

Before contributing, familiarize yourself with the project structure and the documentation inside the `docs/` directory.

---

## 2. Getting Started

### Prerequisites

Make sure you have installed:

- Git
- Node.js and npm
- Python 3.10+
- A code editor such as Visual Studio Code

### Clone the Repository

```bash
git clone https://github.com/Cshalya30/ChillGuard-SIH-.git

cd ChillGuard-SIH-
```

### Install Dependencies

Install dependencies separately for each component.

**Backend:**

```bash
cd backend
npm install
```

**Frontend:**

```bash
cd frontend
npm install
```

**ML Service:**

```bash
cd ml_service
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Refer to the README for environment configuration and service startup instructions.

---

## 3. Development Workflow

We recommend using feature branches instead of making changes directly to the main branch.

### Step 1: Create a Branch

```bash
git checkout main
git pull origin main

git checkout -b feature/your-feature-name
```

For bug fixes:

```bash
git checkout -b fix/your-fix-name
```

For documentation:

```bash
git checkout -b docs/your-documentation-update
```

### Step 2: Make Your Changes

Keep modifications focused and avoid unrelated changes.

When working on a feature:

- Understand the existing implementation first.
- Follow the conventions already used in the project.
- Keep frontend, backend and ML responsibilities separated.
- Avoid introducing unnecessary dependencies.
- Update documentation when functionality changes.

### Step 3: Test Your Changes

Before submitting modifications:

- Check that the application starts correctly.
- Verify affected functionality.
- Check API behaviour where relevant.
- Review browser console output.
- Check backend logs for errors.
- Ensure existing functionality has not been unintentionally broken.

### Step 4: Commit Your Changes

Use clear and descriptive commit messages.

Recommended format:

```text
type: short description
```

Examples:

```bash
git commit -m "feat: improve shipment monitoring"
git commit -m "fix: resolve telemetry processing issue"
git commit -m "docs: update API documentation"
git commit -m "refactor: simplify alert handling"
```

### Step 5: Push Your Branch

```bash
git push origin feature/your-feature-name
```

### Step 6: Submit a Pull Request

Open a pull request against the `main` branch.

Include:

- A clear explanation of the change.
- The problem being addressed.
- Important implementation details.
- Screenshots for interface modifications.
- Testing performed.
- Any known limitations.

---

## 4. Coding Guidelines

### Frontend

- Use TypeScript for application code.
- Prefer reusable React components.
- Keep components focused on individual responsibilities.
- Follow existing styling conventions.
- Avoid unnecessary state duplication.
- Maintain consistent interface behaviour.

### Backend

- Follow the existing Express and TypeScript structure.
- Keep route handlers focused.
- Separate application logic into appropriate services.
- Handle errors consistently.
- Validate incoming data.
- Avoid exposing sensitive configuration values.

### Machine Learning Service

- Keep analytical components modular.
- Document assumptions behind forecasting and risk calculations.
- Handle missing or invalid input appropriately.
- Avoid presenting experimental outputs as validated predictions.
- Preserve compatibility with the backend integration.

### Database

- Avoid destructive database operations outside the intended development environment.
- Document schema changes.
- Consider the impact of database modifications on existing application functionality.
- Never introduce real sensitive shipment data into demonstration datasets.

---

## 5. Documentation Guidelines

Documentation is an important part of the project.

When making significant changes:

- Update the README if setup instructions change.
- Update `docs/ARCHITECTURE.md` if system components or interactions change.
- Update `docs/API.md` when API routes or behaviour change.
- Include useful explanations for non-obvious implementation decisions.

Keep documentation accurate and consistent with the actual codebase.

---

## 6. Reporting Bugs

When reporting a bug, include:

1. A clear description of the problem.
2. Steps required to reproduce it.
3. Expected behaviour.
4. Actual behaviour.
5. Relevant error messages or logs.
6. Environment information where applicable.

Screenshots and short recordings are useful when reporting frontend issues.

---

## 7. Feature Suggestions

Feature suggestions are welcome.

When proposing a new feature, explain:

- The problem it solves.
- How it could improve ChillGuard.
- The components it would affect.
- Potential implementation considerations.

Suggestions related to IoT integration, monitoring reliability, predictive analytics, compliance and operational visibility are particularly relevant.

---

## 8. Security Considerations

Do not commit:

- API keys.
- Passwords.
- Private credentials.
- Production database files.
- Sensitive shipment information.
- Local environment files containing secrets.

Use environment variables for configuration.

Security-related issues should be reported responsibly rather than publicly exposing exploitable details.

---

## 9. Contribution Principles

We value contributions that are:

- Technically sound.
- Clearly documented.
- Focused on solving real problems.
- Consistent with the existing architecture.
- Tested before submission.
- Honest about limitations and assumptions.

Avoid unnecessary complexity and prioritize maintainability.

---

## 10. Acknowledgement

Every meaningful contribution helps improve the reliability, usability and technical quality of ChillGuard.

Thank you for helping improve the project.

---

**ChillGuard | Intelligent Cold-Chain Monitoring & Compliance Platform**
