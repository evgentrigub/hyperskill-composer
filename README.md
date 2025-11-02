# Task Manager API

A containerized task management REST API built with FastAPI and MongoDB, created as part of the [Hyperskill Docker Compose project](https://hyperskill.org/projects/374) to learn the basics of multi-container applications.

## 📋 Overview

This project demonstrates Docker Compose fundamentals by building a two-service application:
- **FastAPI** - Python web framework serving the REST API
- **MongoDB** - NoSQL database for task persistence

## 🛠️ Technologies

- **Python 3.10** with FastAPI and Uvicorn
- **MongoDB 6.0.8** for data storage
- **Docker & Docker Compose** for containerization
- **PyMongo** for database operations

## ✨ Features

- Create, read, and delete tasks
- Search tasks by ID or title
- Retrieve all tasks
- Persistent data storage with MongoDB volumes
- Containerized architecture with service networking
- Environment-based configuration

## 📦 Prerequisites

- Docker
- Docker Compose
- A `.env` file with MongoDB credentials (see Setup)

## 🚀 Setup

1. **Clone the repository** (or navigate to the project directory)

2. **Create a `.env` file** in the project root:
```env
MONGO_INITDB_ROOT_USERNAME=your_username
MONGO_INITDB_ROOT_PASSWORD=your_password
```

3. **Start the application**:
```bash
docker-compose up --build
```

The API will be available at `http://localhost:8000`

## 📖 API Usage

### Create a Task
```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"title":"Learn Docker","description":"Master Docker Compose basics"}' \
  http://localhost:8000/tasks
```

### Get All Tasks
```bash
curl http://localhost:8000/tasks
```

### Get Task by ID
```bash
curl http://localhost:8000/tasks/{task_id}
```

### Get Task by Title
```bash
curl http://localhost:8000/tasks/title/Learn%20Docker
```

### Delete Task
```bash
curl -X DELETE http://localhost:8000/tasks/{task_id}
```

For more detailed API examples (including PowerShell commands), see [api_documentation.md](api_documentation.md).

## 🏗️ Project Structure

```
hyperskill-composer/
├── main.py                 # FastAPI application
├── Dockerfile              # Container definition for the API
├── docker-compose.yaml     # Multi-service orchestration
├── requirements.txt        # Python dependencies
├── api_documentation.md    # Detailed API examples
└── .env                    # Environment variables (not tracked)
```

## 🐳 Docker Compose Architecture

The application uses Docker Compose to orchestrate two services:

- **mongodb**: MongoDB database container with persistent volume storage
- **task-manager-app**: FastAPI application container that depends on MongoDB
- **task-manager-network**: Custom bridge network for inter-service communication
- **task-manager-data**: Named volume for MongoDB data persistence

## 🔧 Useful Commands

```bash
# Start services
docker-compose up

# Start in detached mode
docker-compose up -d

# Rebuild containers
docker-compose up --build

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# View logs
docker-compose logs -f
```

## 🎓 Learning Outcomes

This project covers essential Docker Compose concepts:
- Multi-container application orchestration
- Service networking and dependencies
- Volume management for data persistence
- Environment variable configuration
- Building custom images with Dockerfile
- Port mapping and exposure

## 📝 License

This project was created for educational purposes as part of the Hyperskill learning platform.

