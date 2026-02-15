# Jenkins CI/CD Demo Project

## Objective
This project demonstrates a simple CI/CD pipeline using Jenkins and Docker to automate build and deployment of a Python application.

## What I Did
- Created a small Python app that reads a dataset and calculates average score
- Containerized the application using Docker
- Created a Jenkins pipeline (Jenkinsfile) with stages:
  - Checkout code
  - Install dependencies
  - Run application test
  - Build Docker image
  - Deploy Docker container
- Configured Jenkins to run pipeline on each commit

## Tools Used
- Jenkins
- Docker
- Python
- Pandas

## How to Run in Jenkins
1. Install Jenkins and Docker
2. Create a Pipeline Job in Jenkins
3. Connect to this GitHub repository
4. Run Build
5. Check container using:
   docker ps

## Output
Pipeline builds Docker image and runs the app automatically.
