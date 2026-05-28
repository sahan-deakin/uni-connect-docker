# UniConnect - Docker Setup

UniConnect is a university resource sharing and social platform built using Node.js, Express, MongoDB, and Socket.io.

---

## Requirements

Install these first:

* Docker Desktop

Docker Desktop already includes Docker Compose.

---

## Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/uni-connect-docker.git
cd uni-connect
```

### 2. Start the application

```bash
docker compose up --build
```

The first build may take a minute.

---

## Open the Application

After the containers start, open:

```text
http://localhost:3000
```

---

## API Endpoint

Student endpoint:

```text
GET http://localhost:3000/api/student
```

Example response:

```json
{
  "name": "Sahan Thiranjaya Devage Don",
  "studentId": "s222577043"
}
```

Health check endpoint:

```text
GET http://localhost:3000/health
```

---

## Main Features

* User registration
* User login
* Events page
* Forum page
* Resource sharing
* Real-time updates using Socket.io

---

## Stop the Application

```bash
docker compose down
```

To remove all database data as well:

```bash
docker compose down -v
```

---

## Seed Sample Data (Optional)

```bash
docker compose exec app node scripts/seed.js
docker compose exec app node scripts/seedDashboard.js
```

---

## Project Structure

```text
controllers/   -> Route logic
models/        -> Database models
routes/        -> Express routes
public/        -> Frontend files
scripts/       -> Seed scripts
server.js      -> Main server file
Dockerfile     -> Docker image setup
docker-compose.yml -> Docker services
```
