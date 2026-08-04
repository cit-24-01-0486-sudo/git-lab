# Lab 6 – Kubernetes Fundamentals with Minikube

**Course:** CCS3308 – Virtualization and Containers  
**Student:** [CIT-24-01-0486]  
**Date:** August 2026

## Description
This lab demonstrates core Kubernetes concepts using Minikube:
- Cluster architecture
- Pods and Deployments
- Self-healing
- Scaling
- Services
- Rolling updates & rollbacks
- Multi-tier application (Frontend, API, Cache, Database)
- StatefulSet + PersistentVolumeClaim
- Observability and troubleshooting

## Folder Structure

lab6/
├── k8s/                  # All Kubernetes manifests
├── screenshots/          # Evidence for every task
├── answers.md            # Answers to all Checkpoint Questions
└── README.md             # This file

## How to Run

1. Start Minikube:
   minikube start --driver=docker

2. Apply all manifests:
   kubectl apply -f k8s/

3. Verify:
   kubectl get all

## Screenshots
All required screenshots are available in the `screenshots/` folder, named according to the task numbers.

## Notes
- Frontend image used: `nginx:1.27-alpine` (to avoid pull issues)
- Postgres password: `lab6password`
