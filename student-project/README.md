Markdown
# Task Manager API - Multi-Container Docker Setup

A containerized Task Manager REST API built with Node.js, Express, and MySQL. The environment is configured and managed using Docker and Docker Compose for local development and deployment.

---

## Architecture Overview

The system consists of two isolated services running on a shared bridge network:

* **app**: An Express.js REST API running on Node.js 20 Alpine. The build utilizes Docker layer caching by separating dependency installation (`package.json`) from the source code copy.
* **mysql**: A MySQL 8.0 database container that automatically initializes its schema using `db/init.sql` mounted into `/docker-entrypoint-initdb.d/`.

### Key Technical Details
* **Internal Networking**: Services communicate over a dedicated bridge network (`task_network`). The application reaches the database using the service name `mysql` as its hostname.
* **Startup Dependency**: The application service utilizes a healthcheck condition to wait until MySQL is fully initialized and accepting connections before starting.
* **Data Persistence**: Database storage is mapped to a named Docker volume (`db_data`), ensuring records persist across container restarts and updates.

---

## Project Structure

student-project/
├── db/
│   └── init.sql            # Database schema initialization script
├── .env.example            # Template for environment variables
├── .env                    # Local environment configuration
├── .gitignore
├── db.js                   # MySQL connection pool configuration
├── Dockerfile              # Docker build file for the Node.js service
├── docker-compose.yml      # Multi-container orchestration config
├── package.json            # Node.js dependencies and scripts
├── README.md               # Project documentation
└── server.js               # Express application and route handlers


---

## Setup and Running

### Prerequisites
* Docker Engine (24.0 or higher)
* Docker Compose Plugin (2.0 or higher)

### 1. Environment Configuration
Create a `.env` file from the provided example:

```bash
cp .env.example .env
Ensure the configuration variables match your requirements:

Ini, TOML
PORT=3000
DB_HOST=mysql
DB_PORT=3306
DB_USER=task_user
DB_PASSWORD=task_password
DB_NAME=tasks_db
MYSQL_ROOT_PASSWORD=root_secret
2. Build and Start Containers
Build the application image and run both services in the background:

Bash
docker compose up --build -d
Check the status of the containers:

Bash
docker compose ps
API Testing & Verification
Health Check
Check the API server status and verify database connectivity:

Bash
curl http://localhost:3000/health
Expected response:

JSON
{"status":"ok","db":"connected"}
Create a New Task
Send a POST request to add a task:

Bash
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Complete Docker task manager assignment"}'
Get All Tasks
Retrieve the list of tasks from the database:

Bash
curl http://localhost:3000/tasks
Expected response:

JSON
[
  {
    "id": 1,
    "title": "Complete Docker task manager assignment",
    "completed": 0,
    "created_at": "2026-08-24T17:21:00.000Z"
  }
]
Testing Persistence and Volumes
1. Data Persistence Test (Normal Restart)
Stop the running containers without removing the storage volume:

Bash
docker compose down
docker compose up -d
curl http://localhost:3000/tasks
All tasks previously saved in the database will still be returned.

2. Volume Reset Test (Clean Teardown)
Stop containers and delete the associated volumes:

Bash
docker compose down -v
docker compose up -d
curl http://localhost:3000/tasks
The database will re-initialize fresh, returning an empty array ([]).
