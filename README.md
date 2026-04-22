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

## CI/CD Pipeline Explanation

CI/CD stands for Continuous Integration and Continuous Delivery. In this project, it means that every time code is pushed to the `main` branch, GitHub automatically runs a workflow to check that the application is working correctly.

## How GitHub Actions Works in This Project

This project uses GitHub Actions with the workflow file at `.github/workflows/ci.yml`.

When the workflow runs, it:

1. Checks out the project code
2. Sets up Node.js
3. Installs project dependencies
4. Runs a basic check on the Express app
5. Builds the Docker image
6. Starts the Docker container
7. Calls the `/health` endpoint to verify the app is running

## What Happens When Code Is Pushed

When you push code to the `main` branch:

1. GitHub detects the push
2. The `CI Pipeline` workflow starts automatically
3. Your Node.js app is prepared and checked
4. Docker builds the application image
5. The container is started
6. GitHub Actions tests `http://localhost:3000/health`

If all steps pass, the pipeline succeeds. If any step fails, GitHub shows the error in the Actions tab so you can fix it.

## Folder Structure

```text
Devops_practice/
|-- .github/
|   `-- workflows/
|       `-- ci.yml
|-- src/
|   `-- index.js
|-- .dockerignore
|-- Dockerfile
|-- package.json
|-- package-lock.json
`-- README.md
```
