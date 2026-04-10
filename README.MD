# DevOps Project: Containerization using Docker

## Objective
Containerize a Python application using Docker.

## Steps
1. Created Flask application
2. Created Dockerfile
3. Built Docker image
4. Ran container
5. Verified application

## Run Instructions
docker build -t devops-project .
docker run -d -p 5001:5000 devops-project

## Output
Application runs on http://localhost:5001
