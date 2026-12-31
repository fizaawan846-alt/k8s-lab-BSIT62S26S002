\# Kubernetes and Docker Lab Assignment



\*\*Student Name:\*\* Kainat Fiza  

\*\*Roll Number:\*\* BSIT62S26S002



\## Project Overview

This project demonstrates containerization using Docker and application deployment using Kubernetes.



\## Technologies Used

\- Docker

\- Kubernetes

\- Kind

\- kubectl

\- Git and GitHub

\- Nginx

\- HTML



\## Project Structure

\- `index.html` – Web application homepage

\- `Dockerfile` – Docker image configuration

\- `k8s/deployment.yaml` – Kubernetes deployment configuration

\- `k8s/service.yaml` – Kubernetes service configuration



\## Deployment Details

\- Docker image: `k8s-lab-bsit62s26s002:v1`

\- Kubernetes cluster: `bsit62s26s002`

\- Deployment: `needify-deployment`

\- Replicas: 2

\- Service: `needify-service`

\- Service NodePort: 30080



\## Run the Project

Build Docker image:



```bash

docker build -t k8s-lab-bsit62s26s002:v1 .

```



Load image into Kind:



```bash

kind load docker-image k8s-lab-bsit62s26s002:v1 --name bsit62s26s002

```



Deploy application:



```bash

kubectl apply -f k8s/deployment.yaml

kubectl apply -f k8s/service.yaml

```



Check resources:



```bash

kubectl get all

```



Access application:



```bash

kubectl port-forward service/needify-service 8081:80

```



Open `http://localhost:8081` in your browser.



\## Student Information

\*\*Name:\*\* Kainat Fiza  

\*\*Roll Number:\*\* BSIT62S26S002

