# Task 2: Kubernetes Deployment - Task Manager API

## Author
**Name:** Sandeep Kumar  
**Date:** October 21, 2025  
**GitHub:** https://github.com/SandeepKumar3005

## Overview

Kubernetes deployment of Task Manager REST API with MongoDB, demonstrating container orchestration, high availability with 2 API replicas, and load balancing.

## Architecture

- **MongoDB:** 1 pod (ClusterIP)
- **Task Manager API:** 2 pods (NodePort)
- **Load Balancing:** Automatic traffic distribution
- **High Availability:** Multiple replicas for redundancy

## Quick Start
```bash
# Build Docker image
docker build -t task-manager-api:1.0 .

# Start Minikube
minikube start --driver=docker

# Load image
minikube image load task-manager-api:1.0

# Deploy
kubectl apply -f kubernetes/mongodb-deployment.yaml
kubectl apply -f kubernetes/task-manager-deployment.yaml

# Get URL
minikube service task-manager-service --url
```

## Verify Deployment
```bash
kubectl get pods
kubectl get services
kubectl logs <pod-name>
```

## Screenshots

See `kubernetes/screenshots/` for complete visual documentation:
- Pods running (3 total: 1 MongoDB + 2 API)
- Services configuration
- API testing (GET, PUT, Execute, Search, Delete)

## Technologies

- Java 21, Spring Boot 3.5.6
- MongoDB 8.0
- Docker
- Kubernetes (Minikube)

## Complete Documentation

Full setup and troubleshooting guide: [kubernetes/README.md](kubernetes/README.md)

## Repository

This is Task 2 of the Kaiburr Assessment.

**Task 1 (REST API):** https://github.com/SandeepKumar3005/Kaiburr-Task1-REST-API

**Status:** ✅ Complete