# Containerized Two-Tier Application using Docker

## Project Overview
This project demonstrates the containerization of a two-tier application using Docker and Docker Compose.

## Technologies Used
- Python (Flask)
- MySQL
- Docker
- Docker Compose

## Project Structure
```
TwoTierapp/
├── app.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

## How to Run

Build the image:

```bash
docker build -t twotierapp .
```

Start the application:

```bash
docker-compose up -d
```

Check running containers:

```bash
docker ps
```

Stop the application:

```bash
docker-compose down
```

## Features
- Dockerized Flask application
- MySQL database integration
- Docker Compose for multi-container deployment
- Two-tier architecture
