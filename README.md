# 🚀 DevOps-Cohort-Go

A DevOps learning and project repository built with **Go**, **Docker**, **PostgreSQL**, and **GitHub Actions**.  
The centerpiece is the **DevOps Health Check System** — a containerized service-monitoring dashboard with a modern UI, PostgreSQL backend, and CI/CD pipeline.

---

## 📋 Table of Contents

- [🎯 Main Project — DevOps Health Check](#-main-project---devops-health-check)
- [📁 Repository Structure](#-repository-structure)
- [🚀 Quick Start — Docker Compose](#-quick-start---docker-compose)
- [💻 Local Development](#-local-development)
- [🔧 Configuration](#-configuration)
- [🔌 API Reference](#-api-reference)
- [🖼️ UI Features](#-ui-features)
- [🤖 CI/CD Pipeline](#-cicd-pipeline)
- [🧪 Testing the UI](#-testing-the-ui)
- [🐛 Troubleshooting](#-troubleshooting)
- [🛠️ Go Learning Exercises](#-go-learning-exercises)
- [📄 License](#-license)

---

## 🎯 Main Project — DevOps Health Check

**Location:** `devops-healthcheck/`

A lightweight HTTP server written in Go that monitors the health of services, stores results in PostgreSQL, and includes a beautiful dark-themed UI — all running together via Docker Compose.

### What it does

| Feature | Description |
|---------|-------------|
| **Service Registration** | Register any HTTP/HTTPS service by name and URL |
| **Health Checks** | Automatically checks if a service responds with `200 OK` |
| **Persistent Storage** | Stores service status and timestamps in PostgreSQL |
| **CRUD API** | Create, read, update, and delete services via REST |
| **Re-run All Checks** | Re-check every registered service at once |
| **Modern Dashboard** | Dark-themed UI with stats, donut chart, search, filters, and bulk actions |
| **Auto-refresh** | Auto-refreshes service status every 30 seconds |
| **CSV Export** | Export all service data to CSV |
| **Docker Ready** | Multi-stage Go build + nginx UI + PostgreSQL via Docker Compose |

---

## 📁 Repository Structure

```
DevOps-Cohort-Go/
├── .github/
│   └── workflows/
│       └── docker-publish.yml      # CI/CD: build & push Docker images
├── devops-healthcheck/             # Main project: Health Check System
│   ├── main.go                     # Go HTTP server & route handlers
│   ├── go.mod / go.sum             # Go module definition
│   ├── Dockerfile                  # Multi-stage Go backend build
│   ├── Dockerfile.ui               # Nginx image for the UI
│   ├── docker-compose.yml          # Postgres + App + UI
│   ├── nginx.conf                  # Nginx config for UI container
│   ├── ui.html                     # Frontend dashboard (dark theme)
│   ├── .env.example                # Environment variable template
│   ├── db/
│   │   └── db.go                   # PostgreSQL connection & table setup
│   ├── models/
│   │   └── service.go              # Service struct & CheckHealth()
│   └── colorprint/
│       └── print.go                # Colored terminal output utility
├── .gitignore                      # Excludes .env, binaries, IDE/OS files
├── go.mod / go.sum                 # Root Go module (color demo)
├── main.go1                        # Root color demo
├── README.md                       # This file
├── about_docker.md                 # Docker concepts
├── unshare.md                      # Linux namespaces & containers
├── twelve-factor-app.md            # Twelve-Factor App methodology
├── internship                      # Internship journey notes
└── "project done by till now"      # Project summary notes
```

**Go learning exercises** (in separate folders):
`channels/`, `defer/`, `final-http-server/`, `function/`, `goroutines/`, `grep/`, `hello-world/`, `http-server/`, `if-else/`, `interfaces/`, `loops/`, `package/`, `payment-interface/`, `struct/`, `variable/`

---

## 🚀 Quick Start — Docker Compose

One command starts **PostgreSQL + Go backend + UI** together:

```bash
# Clone the repository
git clone https://github.com/dipakrasal2009/DevOps-Cohort-Go.git
cd DevOps-Cohort-Go/devops-healthcheck

# Copy environment template and edit with your values
cp .env.example .env
# (Edit .env if you want different Postgres credentials)

# Build and start all services
docker compose up --build
```

### Access the application

| Service | URL | Description |
|---------|-----|-------------|
| **UI Dashboard** | http://localhost:3000 | Frontend dashboard |
| **Backend API** | http://localhost:8080 | Go HTTP server |
| **PostgreSQL** | localhost:5432 | Database |

### Docker Compose commands

```bash
# Run in background
docker compose up -d

# View logs
docker compose logs -f

# View logs for a specific service
docker compose logs -f app
docker compose logs -f ui
docker compose logs -f postgres

# Stop everything
docker compose down

# Stop and delete volumes (fresh database)
docker compose down -v

# Rebuild and restart
docker compose up --build -d
```

### Expected output

```
devops-pg           | database system is ready to accept connections
devops-healthcheck  | 🚀 DevOps Health Check System
devops-healthcheck  | ✅ Connected to PostgreSQL
devops-healthcheck  | ✅ Table ready
devops-healthcheck  | Server running on localhost:8080
devops-ui           | nginx: ready to accept connections
```

---

## 💻 Local Development (Without Docker)

### Prerequisites

- [Go](https://golang.org/dl/) 1.21+
- [Docker](https://www.docker.com/) (for PostgreSQL only)

### Step 1 — Start PostgreSQL

```bash
docker run --name devops-pg \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=admin123 \
  -e POSTGRES_DB=healthcheck \
  -p 5432:5432 \
  -d postgres
```

### Step 2 — Install dependencies

```bash
cd devops-healthcheck
go mod tidy
```

### Step 3 — Run the backend

```bash
go run main.go
```

### Step 4 — Open the UI

```bash
python3 -m http.server 3000
# Then open http://localhost:3000/ui.html
```

---

## 🔧 Configuration

Copy `.env.example` to `.env` and adjust as needed:

```bash
cp devops-healthcheck/.env.example devops-healthcheck/.env
```

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_USER` | `admin` | PostgreSQL username |
| `POSTGRES_PASSWORD` | `admin123` | PostgreSQL password |
| `POSTGRES_DB` | `healthcheck` | PostgreSQL database name |
| `DB_HOST` | `localhost` | Database host for Go backend |
| `DB_PORT` | `5432` | Database port |
| `DB_USER` | `admin` | DB user for Go backend |
| `DB_PASSWORD` | `admin123` | DB password for Go backend |
| `DB_NAME` | `healthcheck` | DB name for Go backend |

### GitHub Secrets (for CI/CD)

Add these in your repo: **Settings → Secrets and variables → Actions**

| Secret | Description |
|--------|-------------|
| `DOCKERHUB_TOKEN` | Docker Hub personal access token |

> Note: The image prefix uses your GitHub repository owner (`dipakrasal2009`) automatically, so no `DOCKERHUB_USERNAME` secret is needed.

---

## 🔌 API Reference

Base URL: `http://localhost:8080`

| Method | Route | Description |
|--------|-------|-------------|
| `GET` | `/` | Home / API status |
| `POST` | `/healthcheck` | Register a service and check its health |
| `GET` | `/services` | Get all registered services |
| `GET` | `/services/{name}` | Get a single service by name |
| `PUT` | `/services/{name}` | Update a service and re-check its health |
| `DELETE` | `/services/{name}` | Delete a service by name |
| `POST` | `/runall` | Re-run health checks on all services |

### Example: Register a service

```bash
curl -X POST http://localhost:8080/healthcheck \
  -H "Content-Type: application/json" \
  -d '{"Name":"google","URL":"https://google.com"}'
```

### Example: Get all services

```bash
curl http://localhost:8080/services
```

### Example: Delete a service

```bash
curl -X DELETE http://localhost:8080/services/google
```

### Database schema

```sql
CREATE TABLE IF NOT EXISTS services (
    id        SERIAL PRIMARY KEY,
    name      VARCHAR(100) UNIQUE,
    url       VARCHAR(255),
    healthy   BOOLEAN,
    timestamp VARCHAR(50)
);
```

---

## 🖼️ UI Features

The dashboard at **http://localhost:3000** provides:

- **Stats cards** — Total services, healthy, unhealthy, and health score %
- **Health distribution donut chart** — Visual healthy vs. unhealthy ratio
- **Search** — Filter services by name or URL (`/` keyboard shortcut)
- **Filter tabs** — All / Healthy / Unhealthy with live counts
- **Sorting** — Default, name A–Z, unhealthy first, recently checked
- **Service cards** — Status badge, URL link, last checked time, ID
- **Register / Edit form** — Add or update services with inline validation
- **Re-check** — Refresh a single service's health
- **Run all checks** — Re-check every service at once
- **Auto-refresh** — Automatic refresh every 30 seconds (toggleable)
- **Bulk actions** — Select multiple services and delete them together
- **CSV export** — Download all service data as CSV
- **Sample data** — One-click button to add demo services
- **Light/Dark theme** — Toggle and persist your preference
- **Responsive** — Works on desktop and mobile
- **Keyboard shortcuts:** `/` search · `N` new service · `Esc` close

---

## 🤖 CI/CD Pipeline

**File:** `.github/workflows/docker-publish.yml`

The pipeline runs on every push to `main` or `dev`:

1. **Checkout** — pulls the code
2. **Verify Go build** — runs `go build ./...` to catch compile errors
3. **Docker Hub login** — authenticates with your Docker Hub token
4. **Build & push backend** — `dipakrasal2009/devops-healthcheck-app:TAG` and `:latest`
5. **Build & push UI** — `dipakrasal2009/devops-healthcheck-ui:TAG` and `:latest`
6. **Update compose tags** — updates `docker-compose.yml` with the new SHA tag
7. **Commit compose** — pushes the updated `docker-compose.yml` back to `main`

Images are tagged with the git short SHA (for version tracking) and `latest`.

View pipeline runs: **https://github.com/dipakrasal2009/DevOps-Cohort-Go/actions**

---

## 🧪 Testing the UI

The UI was verified with browser automation:

- ✅ Cards load from the API
- ✅ Search, filter, and sort work
- ✅ Theme toggle (dark ↔ light) persists
- ✅ Sample services can be added and deleted
- ✅ CSV export triggers successfully
- ✅ Bulk select and bulk delete work
- ✅ Add/edit service forms work with URL normalization
- ✅ Dark, light, and mobile layouts render correctly

---

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| App can't reach database (`connection refused`) | `docker compose down && docker compose up --build` |
| Table constraint error (`42P10`) | Drop the table and restart: `docker exec -it devops-pg psql -U admin -d healthcheck -c "DROP TABLE IF EXISTS services;"` then `docker compose down -v && docker compose up --build` |
| Old volume data causing Postgres errors | `docker compose down -v && docker compose up --build` |
| UI can't connect to backend | `docker compose ps` then `curl http://localhost:8080/` |
| Module path error (local dev) | `cd devops-healthcheck && go mod init github.com/dipakrasal2009/DevOps-Cohort-Go/devops-healthcheck && go mod tidy` |
| Pipeline fails with invalid image tag | Ensure you're on the latest `dev` branch — tags now use `github.repository_owner` |

### Verify database

```bash
# View all services
docker exec -it devops-pg psql -U admin -d healthcheck -c "SELECT * FROM services;"

# Check table structure
docker exec -it devops-pg psql -U admin -d healthcheck -c "\d services"

# Count services
docker exec -it devops-pg psql -U admin -d healthcheck -c "SELECT COUNT(*) FROM services;"
```

---

## 🛠️ Go Learning Exercises

This repository also contains Go practice programs for learning fundamentals:

| Folder | Topic |
|--------|-------|
| `hello-world/` | First Go program |
| `variable/` | Variables and constants |
| `loops/` | Loops in Go |
| `if-else/` | Conditional statements |
| `function/` | Functions |
| `struct/` | Structs and methods |
| `interfaces/` | Interfaces |
| `payment-interface/` | Interface-based payment methods (UPI, Credit Card) |
| `channels/` | Goroutine channels |
| `goroutines/` | Concurrent execution with goroutines |
| `defer/` | Defer statements |
| `package/` | Custom packages and modules |
| `grep/` | CLI grep clone with `-n`, `-A`, `-B`, `-c` flags |
| `http-server/` | HTTP CRUD server with PostgreSQL |
| `final-http-server/` | HTTP request inspection demo |

---

## 📄 License

MIT License. See the repository for details.

---

<div align="center">
  <b>Built with Go · Docker · PostgreSQL · Nginx · GitHub Actions</b>
</div>
