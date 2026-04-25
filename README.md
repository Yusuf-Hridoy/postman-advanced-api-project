# 🚀 Postman Advanced API Automation Project

![CI](https://github.com/YOUR_USERNAME/postman-advanced-api-project/actions/workflows/api-tests.yml/badge.svg)
![Newman](https://img.shields.io/badge/Newman-CLI-orange)
![Postman](https://img.shields.io/badge/Postman-Collection-FF6C37)
![License](https://img.shields.io/badge/License-ISC-blue)

> An advanced API automation project built with Postman and Newman, covering authentication, request chaining, schema validation, data-driven testing, and CI/CD via GitHub Actions.

---

## 📌 Project Overview

This project demonstrates end-to-end API test automation against the [Restful Booker API](https://restful-booker.herokuapp.com) — a free hotel booking practice API. It is structured as a portfolio project showcasing real-world QA automation skills.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| [Postman](https://www.postman.com/) | API collection & test scripting |
| [Newman](https://github.com/postmanlabs/newman) | CLI test runner |
| [newman-reporter-htmlextra](https://github.com/DannyDainton/newman-reporter-htmlextra) | HTML test reports |
| [GitHub Actions](https://github.com/features/actions) | CI/CD pipeline |
| Node.js 24 | Runtime environment |

---

## 📁 Project Structure

```
postman-advanced-api-project/
├── collections/
│   └── Adv.postman_collection.json         # Main Postman collection
├── environments/
│   └── Restful Booker DEV.postman_environment.json  # Environment variables
├── data/
│   ├── bookings.csv                         # CSV data for data-driven tests
│   └── bookings.json                        # JSON data for data-driven tests
├── reports/                                 # Generated HTML reports (git ignored)
├── .github/
│   └── workflows/
│       └── api-tests.yml                   # GitHub Actions workflow
├── package.json
└── README.md
```

---

## ✅ Features Covered

### 🔐 Phase 2 — Auth Flow
- Token generation via `/auth` endpoint
- Auto-capture and store token using `pm.environment.set()`
- Collection-level auth so all requests inherit the token automatically

### 🔗 Phase 3 — Request Chaining
- Create Booking → extract `booking_id` → chain into Get, Update, Delete
- Dynamic variables passed across requests using environment variables

### 📋 Phase 4 — Custom Assertions & Schema Validation
- **Level 1** — Status code, response time, content-type checks
- **Level 2** — JSON schema validation using `tv4`
- **Level 3** — Business logic checks (e.g. checkin before checkout, positive price)

### 📊 Phase 5 — Data Driven Testing
- CSV and JSON data files with 5 booking records
- Collection Runner iterates through each record automatically
- Assertions validate response values against data file values per iteration

### ⚡ Phase 6 — Newman CLI
- Run full collection from terminal with one command
- Generate beautiful HTML reports via `newman-reporter-htmlextra`
- Separate commands for full suite and data-driven tests

### 🚀 Phase 7 — GitHub Actions CI/CD
- Triggers on every push and pull request to `main`
- Runs full test suite and data-driven tests
- Uploads HTML reports as downloadable artifacts

---

## 🔑 API Under Test

**Base URL:** `https://restful-booker.herokuapp.com`

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/ping` | Health check |
| `POST` | `/auth` | Generate auth token |
| `GET` | `/booking` | Get all bookings |
| `GET` | `/booking/:id` | Get single booking |
| `POST` | `/booking` | Create new booking |
| `PUT` | `/booking/:id` | Full update booking |
| `PATCH` | `/booking/:id` | Partial update booking |
| `DELETE` | `/booking/:id` | Delete booking |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 24+
- Newman & HTML reporter

```bash
npm install -g newman
npm install -g newman-reporter-htmlextra
```

### Run Full Test Suite
```bash
npm test
```

### Run Data Driven Tests
```bash
npm run test:data
```

### Run via CLI (no report)
```bash
npm run test:cli
```

---

## 📊 Test Reports

After running tests, open the generated report:

**Windows:**
```bash
start reports/report.html
```

**Mac/Linux:**
```bash
open reports/report.html
```

Reports are also available as downloadable artifacts in the **GitHub Actions** run.

---

## 🔄 CI/CD Pipeline

The GitHub Actions workflow triggers on:
- ✅ Every push to `main`
- ✅ Every pull request to `main`
- ✅ Manual trigger via GitHub UI (`workflow_dispatch`)

### Pipeline Steps
```
Checkout → Setup Node.js 24 → Install Newman → Run API Tests → Run Data Driven Tests → Upload Reports
```

---
