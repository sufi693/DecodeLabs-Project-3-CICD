# Project 3: CI/CD Pipeline Basics

## Overview
This project demonstrates a complete CI/CD (Continuous Integration / Continuous Deployment) pipeline for an **Inventory Management System** built with Node.js, Docker, and Kubernetes.

## Goal
Understand the concept of Continuous Integration and Continuous Deployment by building an automated pipeline that builds, tests, and prepares code for deployment.

## Tech Stack
- **Application:** Node.js, Express.js, EJS, MySQL
- **Containerization:** Docker
- **Orchestration:** Kubernetes
- **CI/CD:** GitHub Actions

## Pipeline Stages

```
[Push Code] → [Test] → [Build Docker Image] → [Deploy to Kubernetes]
```

### Stage 1: Test
- Sets up a MySQL service container
- Installs dependencies (`npm ci`)
- Runs database health check to verify connectivity

### Stage 2: Build
- Builds Docker image using `Dockerfile`
- Tags image with `latest` and commit SHA
- Saves image as artifact for deployment

### Stage 3: Deploy
- Downloads built Docker image
- Provides deployment instructions for Kubernetes
- Triggers only on push to `main` branch

## Project Structure
```
Project-3-CICD/
├── .github/workflows/
│   └── ci-cd.yaml            # CI/CD Pipeline definition
├── k8s/
│   ├── deployment.yaml       # Kubernetes Deployment
│   └── service.yaml          # Kubernetes Service
├── config/
│   └── database.js           # Database configuration
├── middleware/
│   └── auth.js               # Authentication middleware
├── routes/
│   ├── auth.js               # Auth routes
│   └── inventory.js          # Inventory CRUD routes
├── views/                    # EJS templates
├── app.js                    # Main application entry
├── Dockerfile                # Docker build instructions
├── package.json              # Node.js dependencies
└── init.sql                  # Database schema
```

## How to Run Locally
```bash
npm install
npm run dev
```

## How the CI/CD Pipeline Works
1. Developer pushes code to `main` branch
2. GitHub Actions automatically triggers the pipeline
3. **Test job** verifies the app can connect to database
4. **Build job** creates a Docker image
5. **Deploy job** prepares the image for Kubernetes deployment

## Key Learnings
- CI/CD automates repetitive tasks (testing, building, deploying)
- Pipelines ensure code quality before deployment
- Docker provides consistent environments across stages
- GitHub Actions provides free CI/CD for public repositories

---
*DecodeLabs Internship | Batch 2026*
