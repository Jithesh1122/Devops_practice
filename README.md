# Express CI/CD Backend

## Project Description

This project is a minimal Node.js backend application built with Express. It provides a simple root endpoint and a health-check endpoint, making it a clean starting point for local development, Docker usage, and CI/CD practice.

## How to Run Locally

Install dependencies:

```bash
npm install
```

Start the application:

```bash
npm start
```

The server runs on `http://localhost:3000`.

## How to Build Docker Image

```bash
docker build -t express-cicd-backend .
```

## How to Run Container

```bash
docker run -p 3000:3000 express-cicd-backend
```

The containerized app will be available at `http://localhost:3000`.

## Folder Structure

```text
Devops_practice/
|-- src/
|   `-- index.js
|-- .dockerignore
|-- Dockerfile
|-- package.json
|-- package-lock.json
`-- README.md
```
