# Multi-Cloud Task Management Application

A beginner-friendly cloud computing project that deploys a Flask-based Task Management Application using Docker, Kubernetes, AWS, GCP and GitHub Actions.

## Project Overview

The project demonstrates how to containerize and deploy a web application across two cloud platforms: Amazon Web Services (AWS) and Google Cloud Platform (GCP).

It uses Kubernetes for container orchestration and GitHub Actions for Continuous Integration and Continuous Deployment (CI/CD).

## Problem Statement

Managing daily tasks manually can be difficult. This project provides a web-based application where users can create, view, update and delete tasks.

The application is containerized and deployed using cloud infrastructure to demonstrate scalable and automated deployment practices.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | Web framework |
| HTML/CSS | User interface |
| Docker | Containerization |
| Kubernetes | Container orchestration |
| AWS ECR | Docker image repository |
| AWS EKS | Kubernetes deployment |
| Google GKE | Kubernetes deployment |
| GitHub Actions | CI/CD automation |
| Git | Version control |

## Project Architecture

Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   v
Docker Build
   |
   +----------------------+
   |                      |
   v                      v
AWS ECR                GCP Artifact Registry
   |                      |
   v                      v
AWS EKS                 Google GKE
   |                      |
   v                      v
Task Management Application

Note: AWS and GCP are separate deployment environments.

## Application Features

- Create new tasks
- View available tasks
- Update existing tasks
- Delete tasks
- Web-based user interface

## Project Structure

multi-cloud-task-manager/
|
|-- app/
|-- docs/
|-- tests/
|-- k8s/
|-- .github/
|   |-- workflows/
|-- Dockerfile
|-- requirements.txt
|-- eks-cluster.yaml
|-- README.md

## Run the Application Locally

Clone the repository:

    git clone https://github.com/srujanbgowda/Multi-cloud-task-manager.git

Navigate into the project:

    cd Multi-cloud-task-manager

Install dependencies:

    pip install -r requirements.txt

Run the Flask application using the project's application entry point.

## Build Docker Image

    docker build -t task-manager:v1 .

Run the container:

    docker run -p 5000:5000 task-manager:v1

## Kubernetes Deployment

Apply the Kubernetes configuration:

    kubectl apply -f k8s/

Check deployments:

    kubectl get deployments

Check pods:

    kubectl get pods

Check services:

    kubectl get services

## AWS Deployment

Cloud Platform: Amazon Web Services

Container Registry: Amazon ECR

Kubernetes Service: Amazon EKS

AWS Region: ap-south-1

EKS Cluster: task-manager-eks

The application is deployed on AWS EKS and exposed through a Kubernetes LoadBalancer service.

## GCP Deployment

Cloud Platform: Google Cloud Platform

Kubernetes Service: Google Kubernetes Engine (GKE)

The project also includes a GKE deployment environment.

## CI/CD Pipeline

GitHub Actions automates the deployment workflow.

1. Developer pushes code to GitHub.
2. GitHub Actions starts the workflow.
3. Docker image is built.
4. Image is pushed to the container registry.
5. Kubernetes deployment is updated.
6. Application runs on the cloud platform.

## Repository

GitHub:
https://github.com/srujanbgowda/Multi-cloud-task-manager

## Project Objective

The main objective is to gain practical experience with:

- Multi-cloud computing
- Docker containerization
- Kubernetes orchestration
- AWS EKS and GCP GKE
- Container registries
- CI/CD automation
- Cloud deployment

## Author

Srujan H B

