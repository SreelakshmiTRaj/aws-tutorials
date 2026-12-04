# Docker Advanced Deployment using Docker and AWS

A step-by-step guide to preparing a web application for production using Docker and AWS, covering containerization, networking, persistent storage, Amazon ECR, Docker Swarm, rolling updates, and vulnerability scanning.

📄 [Full tutorial PDF](Docker_Advanced_Deployment.pdf)

---

## Overview

Docker lets applications be packaged and deployed consistently across different environments. This tutorial walks through the complete workflow of taking a simple web application from a local container to a scaled, updated, and security-scanned deployment on AWS.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Ubuntu Server | Development environment |
| Docker | Containerization |
| Nginx | Web server |
| Docker Bridge Network | Container networking |
| Docker Volumes | Persistent storage |
| Amazon ECR | Image repository |
| AWS CLI | AWS authentication |
| Docker Swarm | Container orchestration |
| Trivy | Vulnerability scanning |

## Objectives

- Containerize a web application using Docker
- Configure Docker networking and persistent storage
- Store Docker images in Amazon Elastic Container Registry (ECR)
- Deploy and scale applications using Docker Swarm
- Perform vulnerability scanning using Trivy and Amazon ECR
- Apply Docker security best practices to create production-ready images

## Prerequisites

Make sure the following are available on the Ubuntu server:

- Ubuntu Server
- Docker installed and running
- AWS CLI installed and configured
- An AWS account with access to Amazon ECR
- Trivy installed

Verify the installations:

```bash
docker --version
aws --version
trivy --version
```

---

## Step 1: Create the Web Application

Create a project directory.

```bash
mkdir html-web-app
cd html-web-app
```

Create and open the HTML file.

```bash
touch index.html
nano index.html
```

Paste the following code:

```html
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Docker Advanced Deployment</title>
</head>
<body>
   <h1>Welcome to Docker Advanced Deployment</h1>
   <p>This web application is deployed using Docker and AWS.</p>
</body>
</html>
```

## Step 2: Containerize the Application

Create a file named `Dockerfile` in the project directory:

```dockerfile
FROM nginx:alpine

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build the image.

```bash
docker build -t html-web-app .
```

Run the container.

```bash
docker run -d -p 80:80 --name html-container html-web-app
```

Verify the container is running, then open the application in a browser:

```bash
docker ps
```

```
http://<EC2-Public-IP>
```

## Step 3: Configure Docker Networking

Docker networks let containers communicate with each other while staying isolated from the host system. In this step, a custom bridge network is created so multiple containers can talk to each other.

**Create a bridge network**

```bash
docker network create app-network
docker network ls
```

**Deploy two containers on the network**

```bash
docker run -d --name web1 --network app-network nginx:alpine
docker run -d --name web2 --network app-network nginx:alpine
```

**Verify container communication**

Open a shell in the first container and install a ping utility.

```bash
docker exec -it web1 sh
apk add --no-cache iputils
```

Test communication with the second container by name.

```bash
ping web2
```

Containers on the same custom bridge network can reach each other using their container names.

**Explore host network mode**

```bash
docker run -d --network host --name host-container nginx:alpine
```

Unlike the bridge network, host mode lets the container share the host's networking stack instead of creating an isolated network.

## Step 4: Configure Persistent Storage

Containers are ephemeral, so any data stored inside a container is lost when it is removed. Docker provides **Volumes** and **Bind Mounts** to persist data beyond the lifecycle of a container.

### Named Volume

Create a volume.

```bash
docker volume create app-data
```

Run a container with the volume attached.

```bash
docker run -d \
--name volume-container \
-v app-data:/usr/share/nginx/html \
nginx:alpine
```

Create a sample file inside the mounted volume.

```bash
docker exec volume-container sh -c "echo 'Persistent Storage Demo' > /usr/share/nginx/html/demo.txt"
docker exec volume-container ls /usr/share/nginx/html
```

**Verify data persistence**

Remove the container.

```bash
docker rm -f volume-container
```

Create a new container using the same volume.

```bash
docker run -d \
--name volume-container-new \
-v app-data:/usr/share/nginx/html \
nginx:alpine
```

Check that the file is still there.

```bash
docker exec volume-container-new ls /usr/share/nginx/html
```

`demo.txt` is still present, confirming that the data persisted after the original container was removed.

### Bind Mount

A bind mount maps a directory from the host machine directly into a container.

```bash
mkdir website-data

docker run -d \
--name bind-container \
-v $(pwd)/website-data:/usr/share/nginx/html \
nginx:alpine
```

Verify the bind mount.

```bash
docker inspect bind-container
```

## Step 5: Push the Docker Image to Amazon ECR

Amazon Elastic Container Registry (ECR) is a fully managed container registry provided by AWS. It lets you store, manage, and retrieve Docker images securely for deployment.

**Create an Amazon ECR repository**

Create a repository named `html-web-app` from the Amazon ECR console.

**Authenticate Docker with Amazon ECR**

```bash
aws ecr get-login-password --region <region> | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.<region>.amazonaws.com
```

**Tag the image**

```bash
docker tag html-web-app:latest <aws-account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:latest
```

**Push the image**

```bash
docker push <aws-account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:latest
```

**Verify the image**

Refresh the Amazon ECR console and open the repository. The uploaded image should now be visible.

## Step 6: Configure Docker Swarm

Docker Swarm is Docker's native container orchestration platform. It lets applications be deployed and managed as services across multiple nodes.

**Initialize Docker Swarm**

```bash
docker swarm init
```

**Verify the Swarm node**

```bash
docker node ls
```

The current node should show the **Leader** status, indicating that it is the manager node.

**Retrieve the worker join token**

```bash
docker swarm join-token worker
```

Docker prints the command to run on another machine to join the swarm as a worker.

## Step 7: Deploy and Scale the Service

Docker Swarm deploys applications as **services**, which can be managed and scaled across the cluster.

**Deploy the application as a Swarm service**

Create a service with a single replica using the image stored in Amazon ECR.

```bash
docker service create \
--name web-service \
--replicas 1 \
-p 8080:80 \
<aws-account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:latest
```

**Scale the service**

Increase the number of replicas from 1 to 5.

```bash
docker service scale web-service=5
```

Verify that all replicas are running.

```bash
docker service ps web-service
```

## Step 8: Perform Rolling Updates

Docker Swarm supports rolling updates, which update an application with minimal downtime by replacing service replicas one at a time.

**Update the web application**

Change `index.html` to show the new version:

```html
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <title>Docker Advanced Deployment</title>
</head>
<body>
   <h1>Welcome to Docker Advanced Deployment</h1>
   <p>This is Version 2.0 of the application.</p>
</body>
</html>
```

**Build and push the updated image**

```bash
docker build -t html-web-app:v2 .
docker tag html-web-app:v2 <account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:v2
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:v2
```

**Update the running service**

```bash
docker service update \
--image <account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:v2 \
--update-parallelism 1 \
--update-delay 10s \
web-service
```

The service updates one replica at a time, so the application stays available throughout the update.

**Verify the update**

```bash
docker service ps web-service
```

Then open `http://<EC2-Public-IP>:8080` in a browser to see Version 2.0.

## Step 9: Perform Vulnerability Scanning with Trivy

Trivy is an open-source vulnerability scanner that helps identify security issues in Docker images before deployment.

**Scan the image**

```bash
trivy image html-web-app:v2
```

To display only **HIGH** and **CRITICAL** vulnerabilities:

```bash
trivy image --severity HIGH,CRITICAL html-web-app:v2
```

**Research selected CVEs**

Review one or more reported CVEs using the **National Vulnerability Database (NVD)** and note the associated severity and available fixes.

## Step 10: Perform Amazon ECR Image Scanning

Amazon ECR has built-in image scanning to identify vulnerabilities in images stored in the repository.

**Enable scan-on-push**

In the Amazon ECR console, go to **Private registry → Features & Settings → Scanning**, choose **Basic scanning**, and enable **Scan on push** for all repositories.

**Push the image**

Pushing the image triggers the scan.

```bash
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/html-web-app:v2
```

**Review scan findings**

```bash
aws ecr describe-image-scan-findings \
--repository-name html-web-app \
--image-id imageTag=v2
```

---

## Conclusion

In this tutorial, a simple web application was containerized with Docker and prepared for production deployment. It was configured with Docker networking and persistent storage, stored in Amazon Elastic Container Registry, deployed and scaled with Docker Swarm, and updated through rolling updates. Finally, vulnerability scanning with Trivy and Amazon ECR was used to build a more secure, production-ready deployment.
