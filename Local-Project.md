# Project Setup Guide

## 1. Installation of Required Tools
To run the project correctly, install the following tools:

- **Docker Desktop** – A tool for working with containers.
  - Download and install: [Docker Desktop](https://www.docker.com/products/docker-desktop/)

- **Minikube** – A local Kubernetes cluster.
  - Download and install: [Minikube](https://minikube.sigs.k8s.io/docs/start/)

- **kubectl** – A command-line tool for managing Kubernetes clusters.
  - Download and install: [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)
  - Verify the installation using the command:
    ```sh
    kubectl version --client
    ```

## 2. Setting Up PostgreSQL
- Ensure that **PostgreSQL** is installed and running on **port 5432**.
- If PostgreSQL is not installed, download and install it from [the official site](https://www.postgresql.org/download/).
- Verify that the server is running with:
  ```sh
  psql -U postgres -c "SELECT version();"
  ```

## 3. Cloning Repositories
1. Create a folder named `licensepro` in any convenient location.
2. Clone the next GitHub repositories:
   ```sh
   https://github.com/License-Managemen-Solutions/licensepro-web-app.git
   https://github.com/License-Managemen-Solutions/licensepro-stripe-subscription-service.git   
   https://github.com/License-Managemen-Solutions/licensepro-stripe-listener-service.git
   https://github.com/License-Managemen-Solutions/licensepro-cognito-authentication-service.git
   https://github.com/License-Managemen-Solutions/licensepro-user-service.git
   https://github.com/License-Managemen-Solutions/licensepro-account-service.git
   https://github.com/License-Managemen-Solutions/licensepro-jurisdiction-service.git
   https://github.com/License-Managemen-Solutions/licensepro-license-service.git
   https://github.com/License-Managemen-Solutions/licensepro-license-renewal-service.git
   https://github.com/License-Managemen-Solutions/licensepro-feature-service.git
   https://github.com/License-Managemen-Solutions/licensepro-audit-logs-service.git   
   https://github.com/License-Managemen-Solutions/licensepro-devops-migrations.git
   ```

## 4. Preparing Scripts
1. Copy the **build-images.bat** file into the root `licensepro` folder.
2. Navigate to the `licensepro/licensepro-devops-migrations/tools` folder.
3. Open the **apply-changelogs.bat** file, edit it if necessary.
4. Run this file either by double-clicking it or using the command line:
   ```sh
   apply-changelogs.bat
   ```

## 5. Starting Minikube
1. Open a terminal and execute:
   ```sh
   minikube start
   ```
2. For a more convenient way to configure Minikube parameters, use the **minikube-menu.bat** script.
3. Ensure that **Docker Desktop** and **Minikube** are running.
   - Check Minikube status:
     ```sh
     minikube status
     ```
   - Verify that Docker is running:
     ```sh
     docker version
     ```

## 6. Compiling Microservices and Uploading to Minikube
1. Navigate to the `licensepro` folder.
2. Run the **build-images.bat** script:
   ```sh
   build-images.bat
   ```
3. Wait for the compilation and Docker image upload process to complete.

## 7. Deploying Applications in Minikube
1. Ensure you are in the `licensepro` folder.
2. Apply the deployment manifest:
   ```sh
   kubectl apply -f deploy-app.yaml
   ```
3. Check running pods:
   ```sh
   kubectl get pods
   ```

After completing all steps, the system should be successfully deployed in the local Kubernetes Minikube cluster.

