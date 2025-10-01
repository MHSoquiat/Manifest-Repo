# Changelog

All notable changes and updates to this repository will be documented in this file.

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
