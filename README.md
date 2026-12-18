# Kubernetes Blue-Green Deployment Project

## Project Overview
This project demonstrates Blue-Green Deployment using Docker and Kubernetes. It helps deploy a new application version without interrupting the existing application.

## Technologies Used
- Git & GitHub
- Docker
- Kubernetes
- YAML
- Nginx
- HTML

## Project Architecture
- **Blue Environment:** Runs the existing application version.
- **Green Environment:** Runs the updated application version.
- **Kubernetes Deployments:** Manage application pods and replicas.
- **Kubernetes Services:** Route traffic between Blue and Green environments.

## Key Features
- Containerized applications using Docker.
- Created Blue and Green Kubernetes Deployments.
- Configured Kubernetes Services.
- Switched traffic from Blue to Green.
- Tested rollback from Green to Blue.
- Verified deployments using kubectl commands.

## Deployment Workflow
1. Build Docker images.
2. Deploy the Blue application.
3. Deploy the Green application.
4. Test both environments.
5. Switch service traffic to Green.
6. Roll back traffic to Blue when required.

## Project Outcome
Successfully implemented Blue-Green Deployment and rollback using Kubernetes Services and Deployments.

## Author
Thaanush S
