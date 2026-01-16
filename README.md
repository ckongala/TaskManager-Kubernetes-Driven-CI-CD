<div align="center">

# ✅ Task Manager

### *Kubernetes-Driven CI/CD Flask Application*

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://mysql.com)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docker.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![AWS](https://img.shields.io/badge/AWS-EKS_|_ECR-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)](https://github.com/features/actions)

---

**A full-stack Task Manager application featuring a RESTful API, containerized deployment, Kubernetes orchestration, and automated CI/CD pipeline with GitHub Actions.**

[Features](#-features) •
[Architecture](#-architecture) •
[Quick Start](#-quick-start) •
[API Reference](#-api-reference) •
[Deployment](#-deployment)

</div>

---

## 📑 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
- [API Reference](#-api-reference)
- [Docker Deployment](#-docker-deployment)
- [Kubernetes Deployment](#-kubernetes-deployment)
- [CI/CD Pipeline](#-cicd-pipeline)
- [Testing](#-testing)
- [Project Structure](#-project-structure)

---

## ✨ Features

<table>
<tr>
<td width="50%">

### 📝 Application Features

- ✅ **CRUD Operations** - Create, Read, Update, Delete tasks
- ✅ **RESTful API** - Clean JSON-based endpoints
- ✅ **Web Interface** - Simple HTML/CSS/JS frontend
- ✅ **MySQL Database** - Persistent data storage
- ✅ **CORS Enabled** - Cross-origin resource sharing

</td>
<td width="50%">

### 🚀 DevOps Features

- ✅ **Containerized** - Docker & Docker Compose
- ✅ **Orchestrated** - Kubernetes deployments
- ✅ **Automated CI/CD** - GitHub Actions pipeline
- ✅ **Cloud Native** - AWS EKS & ECR integration
- ✅ **Tested** - Pytest automated testing

</td>
</tr>
</table>

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ARCHITECTURE OVERVIEW                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────┐         ┌─────────────────────────────────────────┐  │
│   │    Developer    │         │              GitHub                      │  │
│   │                 │──push──►│   ┌─────────────────────────────────┐   │  │
│   └─────────────────┘         │   │       GitHub Actions            │   │  │
│                               │   │   ┌───────────────────────────┐ │   │  │
│                               │   │   │  • Build Docker Image     │ │   │  │
│                               │   │   │  • Push to ECR            │ │   │  │
│                               │   │   │  • Deploy to EKS          │ │   │  │
│                               │   │   │  • Run Tests              │ │   │  │
│                               │   │   └───────────────────────────┘ │   │  │
│                               │   └─────────────────────────────────┘   │  │
│                               └───────────────────┬─────────────────────┘  │
│                                                   │                        │
│                                                   ▼                        │
│   ┌───────────────────────────────────────────────────────────────────┐   │
│   │                        AWS CLOUD                                   │   │
│   │                                                                    │   │
│   │   ┌─────────────────┐         ┌─────────────────────────────┐    │   │
│   │   │    AWS ECR      │         │         AWS EKS             │    │   │
│   │   │  (Container     │────────►│      (Kubernetes)           │    │   │
│   │   │   Registry)     │         │                             │    │   │
│   │   └─────────────────┘         │  ┌───────┐ ┌───────┐       │    │   │
│   │                               │  │Flask  │ │MySQL  │       │    │   │
│   │                               │  │App Pod│ │DB Pod │       │    │   │
│   │                               │  └───────┘ └───────┘       │    │   │
│   │                               │         │                   │    │   │
│   │                               │    ┌────┴────┐              │    │   │
│   │                               │    │   PV    │              │    │   │
│   │                               │    │(Storage)│              │    │   │
│   │                               │    └─────────┘              │    │   │
│   │                               └─────────────────────────────┘    │   │
│   └───────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Kubernetes Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         KUBERNETES CLUSTER                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                          DEPLOYMENTS                                 │  │
│   │                                                                      │  │
│   │   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │  │
│   │   │   flask-app     │  │    mysql-db     │  │   pytest-app    │    │  │
│   │   │   Deployment    │  │   Deployment    │  │   Deployment    │    │  │
│   │   │                 │  │                 │  │                 │    │  │
│   │   │  ┌───────────┐  │  │  ┌───────────┐  │  │  ┌───────────┐  │    │  │
│   │   │  │Flask:5000 │  │  │  │MySQL:3306 │  │  │  │  Pytest   │  │    │  │
│   │   │  └───────────┘  │  │  └───────────┘  │  │  └───────────┘  │    │  │
│   │   └────────┬────────┘  └────────┬────────┘  └─────────────────┘    │  │
│   │            │                    │                                   │  │
│   └────────────│────────────────────│───────────────────────────────────┘  │
│                │                    │                                       │
│   ┌────────────▼────────────────────▼───────────────────────────────────┐  │
│   │                           SERVICES                                   │  │
│   │                                                                      │  │
│   │   ┌─────────────────────┐      ┌─────────────────────┐              │  │
│   │   │ flask-app-service   │      │ mysql-db-service    │              │  │
│   │   │ Type: LoadBalancer  │      │ Type: ClusterIP     │              │  │
│   │   │ Port: 5000          │      │ Port: 3306          │              │  │
│   │   └─────────────────────┘      └─────────────────────┘              │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐  │
│   │                      PERSISTENT STORAGE                              │  │
│   │                                                                      │  │
│   │   ┌─────────────────┐         ┌─────────────────┐                   │  │
│   │   │ PersistentVolume│◄───────►│     PVC         │                   │  │
│   │   │   (db-pv)       │         │   (db-pvc)      │                   │  │
│   │   │   5Gi           │         │   5Gi           │                   │  │
│   │   └─────────────────┘         └─────────────────┘                   │  │
│   └─────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

<table>
<tr>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=python" width="48" height="48" alt="Python" />
<br>Python
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=flask" width="48" height="48" alt="Flask" />
<br>Flask
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=mysql" width="48" height="48" alt="MySQL" />
<br>MySQL
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=docker" width="48" height="48" alt="Docker" />
<br>Docker
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=kubernetes" width="48" height="48" alt="Kubernetes" />
<br>Kubernetes
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=aws" width="48" height="48" alt="AWS" />
<br>AWS
</td>
<td align="center" width="96">
<img src="https://skillicons.dev/icons?i=githubactions" width="48" height="48" alt="GitHub Actions" />
<br>Actions
</td>
</tr>
</table>

| Category | Technologies |
|:---------|:-------------|
| **Backend** | Python, Flask, Flask-SQLAlchemy, Flask-CORS |
| **Database** | MySQL |
| **Testing** | Pytest |
| **Containerization** | Docker, Docker Compose |
| **Orchestration** | Kubernetes (AWS EKS) |
| **Container Registry** | AWS ECR |
| **CI/CD** | GitHub Actions |
| **Frontend** | HTML, CSS, JavaScript |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.x
- Docker & Docker Compose
- (Optional) kubectl & AWS CLI for Kubernetes deployment

### Local Development

```bash
# Clone the repository
git clone <repository-url>
cd TaskManager-Kubernetes-Driven-CI-CD

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the application (requires MySQL)
python app.py
```

### Quick Start with Docker Compose

```bash
# Build and start all services
docker-compose up --build

# Access the application
# Web UI: http://localhost:5000
# API: http://localhost:5000/tasks
```

---

## 📖 API Reference

### Base URL

```
http://localhost:5000
```

### Endpoints

| Method | Endpoint | Description |
|:------:|:---------|:------------|
| `GET` | `/` | Web interface (HTML page) |
| `GET` | `/tasks` | Get all tasks |
| `GET` | `/tasks/<id>` | Get single task by ID |
| `POST` | `/tasks` | Create new task |
| `PUT` | `/tasks/<id>` | Update existing task |
| `DELETE` | `/tasks/<id>` | Delete task |

### Examples

#### Create Task

```bash
curl -X POST http://localhost:5000/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project",
    "description": "Finish the Kubernetes deployment"
  }'
```

**Response:**
```json
{
  "message": "Task created",
  "task": {
    "title": "Complete project",
    "description": "Finish the Kubernetes deployment"
  }
}
```

#### Get All Tasks

```bash
curl http://localhost:5000/tasks
```

**Response:**
```json
{
  "tasks": [
    {
      "id": 1,
      "title": "Complete project",
      "description": "Finish the Kubernetes deployment",
      "done": false
    }
  ]
}
```

#### Update Task

```bash
curl -X PUT http://localhost:5000/tasks/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete project",
    "description": "Finish the Kubernetes deployment",
    "done": true
  }'
```

#### Delete Task

```bash
curl -X DELETE http://localhost:5000/tasks/1
```

---

## 🐳 Docker Deployment

### Docker Compose Services

```yaml
services:
  app:       # Flask application (Port 5000)
  db:        # MySQL database (Port 3306)
  test:      # Pytest container for testing
```

### Commands

```bash
# Build and start all services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### Service Details

| Service | Image | Port | Description |
|:--------|:------|:-----|:------------|
| `app` | Custom Flask | 5000 | Main application |
| `db` | mysql:latest | 3306 | MySQL database |
| `test` | Custom Flask | - | Runs pytest on startup |

---

## ☸️ Kubernetes Deployment

### Deployment Files

| File | Description |
|:-----|:------------|
| `dep_app.yaml` | Flask application Deployment + LoadBalancer Service |
| `dep_db.yaml` | MySQL Deployment + ClusterIP Service |
| `dep_db_pv.yaml` | PersistentVolume + PersistentVolumeClaim |
| `dep_test.yaml` | Pytest Deployment for testing |

### Manual Deployment

```bash
# Configure kubectl for your cluster
aws eks --region <region> update-kubeconfig --name <cluster-name>

# Apply configurations in order
kubectl apply -f dep_db_pv.yaml    # Create storage first
kubectl apply -f dep_db.yaml       # Deploy MySQL
kubectl apply -f dep_app.yaml      # Deploy Flask app
kubectl apply -f dep_test.yaml     # Deploy tests

# Verify deployments
kubectl get deployments
kubectl get pods
kubectl get services

# Check application status
kubectl rollout status deployment/flask-app

# Get external URL (LoadBalancer)
kubectl get svc flask-app-service
```

### Kubernetes Resources Created

```
┌─────────────────────────────────────────────────────────────────────────────┐
│   kubectl get all                                                           │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   DEPLOYMENTS:                                                             │
│   ├── flask-app      (1 replica)                                           │
│   ├── mysql-db       (1 replica)                                           │
│   └── pytest-app     (1 replica)                                           │
│                                                                             │
│   SERVICES:                                                                │
│   ├── flask-app-service    (LoadBalancer, Port: 5000)                      │
│   ├── mysql-db-service     (ClusterIP, Port: 3306)                         │
│   └── pytest-app-service   (ClusterIP, Port: 8080)                         │
│                                                                             │
│   PERSISTENT VOLUMES:                                                      │
│   ├── db-pv   (5Gi)                                                        │
│   └── db-pvc  (5Gi, Bound)                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflow

The CI/CD pipeline is triggered on every push to the `main` branch.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          CI/CD PIPELINE                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐ │
│   │ Checkout│───►│  Build  │───►│  Push   │───►│ Deploy  │───►│ Verify  │ │
│   │  Code   │    │  Image  │    │ to ECR  │    │ to EKS  │    │ Rollout │ │
│   └─────────┘    └─────────┘    └─────────┘    └─────────┘    └─────────┘ │
│                                                                             │
│   Steps:                                                                   │
│   1. Checkout code from repository                                         │
│   2. Install Docker Compose                                                │
│   3. Configure AWS credentials                                             │
│   4. Login to Amazon ECR                                                   │
│   5. Build Docker image using Docker Compose                               │
│   6. Tag image with commit SHA                                             │
│   7. Push image to ECR                                                     │
│   8. Update Kubernetes deployment file                                     │
│   9. Apply Kubernetes configurations                                       │
│   10. Verify deployment rollout                                            │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Required GitHub Secrets

| Secret | Description |
|:-------|:------------|
| `AWS_ACCESS_KEY_ID` | AWS access key for ECR/EKS |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key |
| `AWS_REGION` | AWS region (e.g., `ap-northeast-1`) |

### Pipeline Trigger

```yaml
on:
  push:
    branches:
      - main
```

---

## 🧪 Testing

### Running Tests Locally

```bash
# Install pytest
pip install pytest

# Run tests
pytest tests/ -v
```

### Test Cases

| Test | Description |
|:-----|:------------|
| `test_index` | Verify home page loads |
| `test_create_task` | Test task creation |
| `test_get_tasks` | Test retrieving all tasks |
| `test_update_task` | Test task update |
| `test_delete_task` | Test task deletion |

### Testing with Docker Compose

```bash
# Run tests in container
docker-compose run test

# Or build and run all (test container runs pytest automatically)
docker-compose up --build
```

---

## 📁 Project Structure

```
TaskManager-Kubernetes-Driven-CI-CD/
│
├── 📄 app.py                    # Flask application (main)
├── 📄 requirements.txt          # Python dependencies
├── 📄 Dockerfile                # Docker image configuration
├── 📄 docker-compose.yaml       # Multi-container Docker setup
│
├── 📁 templates/                # HTML templates
│   └── 📄 index.html            # Web interface
│
├── 📁 static/                   # Static files (CSS, JS)
│   ├── 📁 css/
│   └── 📁 js/
│
├── 📁 tests/                    # Test files
│   └── 📄 test_app.py           # Pytest test cases
│
├── 📁 .github/
│   └── 📁 workflows/
│       └── 📄 ci-cd.yaml        # GitHub Actions CI/CD pipeline
│
├── 📄 dep_app.yaml              # K8s: Flask app Deployment + Service
├── 📄 dep_db.yaml               # K8s: MySQL Deployment + Service
├── 📄 dep_db_pv.yaml            # K8s: PersistentVolume + PVC
├── 📄 dep_test.yaml             # K8s: Pytest Deployment
│
├── 📁 concept/                  # Documentation/concepts
│
├── 📄 .gitignore                # Git ignore rules
└── 📄 README.md                 # This file
```

---

## ⚙️ Configuration

### Environment Variables

| Variable | Description | Default |
|:---------|:------------|:--------|
| `SQLALCHEMY_DATABASE_URI` | Database connection string | `mysql://test_user:test_user_password@db/taskdb` |
| `FLASK_APP` | Flask application file | `app.py` |
| `FLASK_RUN_HOST` | Flask host binding | `0.0.0.0` |

### Database Configuration

```python
# MySQL connection string format
mysql://username:password@host/database

# For Docker Compose
mysql://test_user:test_user_password@db/taskdb

# For Kubernetes
mysql://test_user:test_user_password@mysql-db-service/taskdb
```

---

## 🔧 Troubleshooting

<details>
<summary><b>❌ Database connection error</b></summary>

Ensure MySQL is running and healthy:

```bash
# Docker Compose
docker-compose ps
docker-compose logs db

# Kubernetes
kubectl get pods
kubectl logs deployment/mysql-db
```

</details>

<details>
<summary><b>❌ Flask app not starting</b></summary>

Check if the app is waiting for database:

```bash
# Check logs
docker-compose logs app

# Kubernetes
kubectl logs deployment/flask-app
```

</details>

<details>
<summary><b>❌ CI/CD pipeline failing</b></summary>

- Verify GitHub secrets are set correctly
- Check AWS credentials have proper permissions
- Ensure EKS cluster is running

</details>

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<div align="center">

**Built with ❤️ using Flask, Docker, Kubernetes, and AWS**

⭐ Star this repo if you find it useful!

</div>
