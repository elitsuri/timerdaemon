# TimerDaemon

> C high-precision timer daemon with cron-like scheduling and signal handling

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
C, POSIX, PostgreSQL, Makefile

## 🏗️ Architecture
Backend service with C, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/timerdaemon
cd timerdaemon

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
