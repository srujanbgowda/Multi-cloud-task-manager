# Multi-Cloud Task Manager Architecture

## Project Overview

A Flask-based Task Management Application demonstrating Docker,
Kubernetes, AWS, GCP and GitHub Actions.

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions CI Pipeline]
    C --> D[Docker Build]
    D --> E[AWS ECR]
    E --> F[AWS EKS - Deployment Paused]

    D --> G[Docker Image]
    G --> H[Google Kubernetes Engine - GKE]
    H --> I[Kubernetes Deployment]
    I --> J[LoadBalancer Service]
    J --> K[Task Manager Web Application]

    K --> L[Flask Application]
    L --> M[HTML and CSS Interface]
