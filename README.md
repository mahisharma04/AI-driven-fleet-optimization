# Pune EMS AI

A full-stack, AI-driven ambulance fleet optimization system for Pune Smart City. The stack includes FastAPI, PostgreSQL/PostGIS, Redis, Celery, RL-based dispatch, and a React dashboard.

## Setup

1. Install Docker Desktop.
2. From the workspace root run:
   ```bash
   docker-compose up --build
   ```
3. Backend API: http://localhost:8000
4. Frontend: http://localhost:3000

   Or you can directly launch from the codebase terminal after getting required packages

## Structure

- `backend/` — Python API, ML modules, routing, RL environment.
- `frontend/` — React dashboard.
- `data/` — cached datasets and graph assets.
- `models/` — saved ML and RL models.
