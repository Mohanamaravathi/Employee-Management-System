Employee Management System – DevOps Project

Project Overview

The Employee Management System is a Java Spring Boot application that allows users to manage employee information using REST APIs.

This project demonstrates an end-to-end DevOps workflow by integrating Docker, Jenkins, Docker Hub, and Kubernetes for automated application building and deployment.

Technologies Used

* Programming Language: Java 17
* Backend Framework: Spring Boot
* Database: MySQL
* Build Tool: Maven
* Version Control: Git and GitHub
* Containerization: Docker
* Container Registry: Docker Hub
* CI/CD: Jenkins
* Container Orchestration: Kubernetes
* Development Environment: Ubuntu (WSL2)
* API Testing: Postman

Application Features

* Add new employees.
* View all employees.
* Retrieve employee details by ID.
* Update employee information.
* Delete employee records.
* Store employee information in MySQL.

Project Architecture

Developer → GitHub → Jenkins → Docker Build → Docker Hub → Kubernetes → Application

CI/CD Pipeline

The Jenkins pipeline contains five stages:

1. Checkout: Retrieves source code from GitHub.
2. Build: Builds the Spring Boot application using Maven.
3. Docker Build: Creates a Docker image.
4. Docker Push: Pushes the image to Docker Hub using Jenkins credentials.
5. Kubernetes Deploy: Updates the Kubernetes Deployment with the newly built image.

Docker Hub Repository

Employee Management System – Docker Hub
https://hub.docker.com/r/mohanamaravathi/employee-management-system

Docker images are tagged using the Jenkins build number.

Example:

mohanamaravathi/employee-management-system:6

REST API Endpoints

Base URL: /api/employees

HTTP Method	Endpoint	Description
GET	/api/employees	Get all employees
GET	/api/employees/{id}	Get employee by ID
POST	/api/employees	Add a new employee
PUT	/api/employees/{id}	Update employee
DELETE	/api/employees/{id}	Delete employee

Sample Employee JSON

{
  "name": "Mohan",
  "email": "mohan@gmail.com",
  "department": "IT",
  "salary": 30000
}

Kubernetes Deployment

The application is deployed on Kubernetes using:

* Employee Management Deployment
* MySQL Deployment
* Employee Management Service
* MySQL Service

Application service:

* Service Type: NodePort
* Application Port: 8081
* NodePort: 30081

To check Kubernetes resources:

kubectl get pods
kubectl get deployments
kubectl get services

To access the application through port forwarding:

kubectl port-forward service/employee-management-service 8082:8081

Open:

http://localhost:8082/api/employees

How to Build the Application

Clone the repository:

git clone https://github.com/Mohanamaravathi/Employee-Management-System.git

Navigate to the project directory:

cd Employee-Management-System/employee-management-system

Build the application:

./mvnw clean package -DskipTests

Docker Commands

Build the Docker image:

docker build -t employee-management-system:latest .

Run the Docker container:

docker run -p 8081:8081 employee-management-system:latest

Note: Configure the required database environment variables before running the application.

Tools and Automation

Jenkins is used to automate the CI/CD pipeline. Docker Hub stores the generated images, and Kubernetes deploys the updated application version.

Credentials and database passwords are managed separately and are not stored in the source code.

Project Outcome

Successfully implemented an end-to-end DevOps workflow using Java Spring Boot, MySQL, Docker, GitHub, Jenkins, Docker Hub, and Kubernetes.

The application was deployed successfully, and all four CRUD operations were tested using Postman.

⸻

Project: Employee Management System

Domain: DevOps / Cloud Computing

Developer: Mohan Amaravathi
