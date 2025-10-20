# Changelog

All notable changes and updates to this repository will be documented in this file.

## [1.4.1] - 2025-10-20

### Patch
- Updated the values to not display sensitive information in this repository. 

## [1.4.0] - 2025-10-16

### Added 
- **Datadog**: Added datadog 

### Patch
- **ingress.yaml**: removed annotations or old style annotation
- **datadog-agent.yaml**: Enabling APM Tracing and added required ENV
- **backend-deployment.yaml**: added required env variables for datadog


## [1.3.1] - 2025-10-14

### Patch
- **ingress.yaml**: Added ingress for Azure Kubernetes Service
- **database-deployment.yaml**: Added patch configuration to handle changes from ingress
- **frontend-deployment.yaml**: Changed the REACT_APP_API_URL link

## [1.3.0] - 2025-10-04

### Fixed
- **ingress.yaml**: changed backend ports from 3000 -> 5000
- **values.yaml**: changed backend ports from 3000 -> 5000
- **frontend-deployment.yaml**: changed REACT_APP_API_URL
- **backend-service.yaml**: changed backend ports from 3000 -> 5000

### Added
- **database-init-sql.yaml**: added CREATE EXTENSION IF NOT EXISTS "pgcrypto";
- **backend-deployment.yaml**: added imagePullSecrets and changed backend ports from 3000 -> 5000

### External
- **etc/hosts**: changed minikube ip -> 127.0.0.1 task.local
- **minikube tunnel**: to make ingress work, enable minikube tunnel command

## [1.2.0] - 2025-10-01

### Added
- **ingress.yaml**: For ingress routing (Not working)
- **database-pvc.yaml**: postgres pvc

### Removed
- **Backend Secrets**: Not necessary
- **Database Secrets**: Not necessary

### Fixed
- **templates**: Many files in this folder is fixed in order to make the app work, notable files: deployments, service, and ports

### Replaced:
- **Docker Registry**: Images are now in the gitlab container registry, changes are reflected in `values.yaml`

## [1.1.0] - 2025-09-24

### Added
- **task-app**: Started with the project by creating a helm chart in this folder
- **values.yaml**: Contains the values used by the helm charts, this is not changed and is only derived from the original repository
- **Chart.yaml**: Contains the original values defined by the documentation from the project
- **templates**: Containes the helm templates for frontend, backend, and database. All of the configurations here are either made or configured by Marc Hendri Soquiat. However, despite successful deployment in helm, I was unable to access the frontend and backend on my local device.
- **CHANGELOG.md**: To keep track of the changes on this project. 
- **.gitlab-ci.yml**: GitLab CI/CD Pipeline as defined in the original project repository

## [1.0.0] - 2025-09-18

### Started
- **dev**: This repository is cloned as a project for my DevOps Training. 
