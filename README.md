# Go Task Tracker API

# 🧰 Go Task Tracker API

A lightweight, production-ready REST API built with **Go**, **Gin**, and **PostgreSQL** for managing personal tasks.
This project demonstrates clean backend architecture, JWT-based authentication, Dockerized deployment, and CI/CD integration.

---

## 🚀 Features

* User registration & login with **JWT authentication**
* CRUD operations for tasks
* Task filtering by status and due date
* PostgreSQL database integration with **GORM**
* Secure password hashing (bcrypt)
* Configurable via environment variables
* Unit & integration testing
* **Docker Compose** setup for local development
* **CI/CD pipeline** using GitHub Actions

---

## 🧱 Tech Stack

| Layer              | Technology                      |
| ------------------ | ------------------------------- |
| **Language**       | Go 1.21+                        |
| **Web Framework**  | Gin                             |
| **Database**       | PostgreSQL                      |
| **ORM**            | GORM                            |
| **Authentication** | JWT (github.com/golang-jwt/jwt) |
| **Testing**        | Go `testing` package, Testify   |
| **Deployment**     | Docker & docker-compose         |
| **CI/CD**          | GitHub Actions                  |

---

## 📂 Project Structure

```
go-task-api/
│
├── cmd/
│   └── main.go                # App entry point
│
├── internal/
│   ├── database/
│   │   └── db.go              # DB connection and migrations
│   ├── handlers/
│   │   ├── auth_handler.go    # Register/Login handlers
│   │   └── task_handler.go    # Task CRUD handlers
│   ├── middleware/
│   │   └── auth.go            # JWT validation middleware
│   ├── models/
│   │   ├── user.go
│   │   └── task.go
│   └── routes/
│       └── router.go          # Route definitions
│
├── tests/
│   ├── auth_test.go
│   └── task_test.go
│
├── Dockerfile
├── docker-compose.yml
├── go.mod
├── go.sum
├── .env.example
├── .github/workflows/ci.yml
└── README.md
```

---

## ⚙️ Setup Instructions

### **1. Clone the repository**

```bash
git clone https://github.com/<your-username>/go-task-api.git
cd go-task-api
```

### **2. Configure environment variables**

Copy `.env.example` → `.env` and update your credentials:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=go_task_db
JWT_SECRET=supersecretkey
```

### **3. Run locally**

```bash
go mod tidy
go run ./cmd/main.go
```

### **4. Run with Docker**

```bash
docker-compose up --build
```

This starts both the API and PostgreSQL containers.

---

## 🧩 API Endpoints

| Method   | Endpoint     | Description                     | Auth Required |
| -------- | ------------ | ------------------------------- | ------------- |
| `POST`   | `/register`  | Create a new user               | ❌             |
| `POST`   | `/login`     | Authenticate user and issue JWT | ❌             |
| `GET`    | `/tasks`     | Get all tasks for current user  | ✅             |
| `POST`   | `/tasks`     | Create a new task               | ✅             |
| `GET`    | `/tasks/:id` | Get specific task               | ✅             |
| `PUT`    | `/tasks/:id` | Update task                     | ✅             |
| `DELETE` | `/tasks/:id` | Delete task                     | ✅             |

---

## 🧠 Data Model

### **User**

| Field         | Type      | Description            |
| ------------- | --------- | ---------------------- |
| id            | UUID      | Primary key            |
| name          | string    | Full name              |
| email         | string    | Unique                 |
| password_hash | string    | Bcrypt hashed password |
| created_at    | timestamp |                        |

### **Task**

| Field       | Type                             | Description           |
| ----------- | -------------------------------- | --------------------- |
| id          | UUID                             | Primary key           |
| title       | string                           | Task title            |
| description | text                             | Optional details      |
| status      | enum(pending, in-progress, done) | Task state            |
| due_date    | date                             | Optional              |
| user_id     | UUID                             | Foreign key to `User` |
| created_at  | timestamp                        |                       |
| updated_at  | timestamp                        |                       |

---

## 🧪 Testing

Run tests:

```bash
go test ./... -v
```

Testing stack:

* **Unit tests:** Isolated service logic and handlers
* **Integration tests:** Database operations via Docker test container

Coverage report:

```bash
go test ./... -cover
```

---

## 🔁 CI/CD

Continuous integration runs on every push and pull request.

**GitHub Actions Workflow:**

* Installs dependencies
* Runs tests and lint checks
* Reports status on PRs

```yaml
# .github/workflows/ci.yml
name: Go CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Go
        uses: actions/setup-go@v4
        with:
          go-version: 1.21
      - run: go mod tidy
      - run: go test ./... -v
```

---

## 🐳 Docker Setup

```bash
docker-compose up --build
```

Example `docker-compose.yml`:

```yaml
version: '3'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    env_file: .env
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      POSTGRES_DB: go_task_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```

---

## 📐 Scalability & Design Notes

* The API layer is **stateless** — user sessions are represented only by JWTs.
* Future improvements:

  * Redis caching for frequent queries
  * Asynchronous job queue for background tasks
  * Role-based access control
  * OpenAPI (Swagger) documentation

---

## 🧩 Code Quality

This project follows:

* **Go best practices:** idiomatic error handling, small functions, clear naming
* **Linting:** `golangci-lint`
* **Formatting:** `gofmt` enforced via CI
* **Documentation:** Each handler and model includes GoDoc-style comments

---

## 👤 Author

Kate Le 

Backend Developer | Go • Python • PostgreSQL
[LinkedIn](#) • [GitHub](#) • [Portfolio](#)

---

🏷️ License

This project is licensed under the MIT License.

---

## 🏷️ License

This project is licensed under the MIT License.

---

Would you like me to write a **matching `.env.example` file** and **`docker-compose.yml`** next — so you can paste them directly into your repo and have it ready for your first commit?

