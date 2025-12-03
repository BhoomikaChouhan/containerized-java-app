# Containerized VProfile Application

![Docker](https://img.shields.io/badge/Container-Docker-blue)
![Java](https://img.shields.io/badge/App-Java-orange)
![MySQL](https://img.shields.io/badge/DB-MySQL-blue)
![Nginx](https://img.shields.io/badge/Web-Nginx-green)

## 📖 Project Overview

This project containerizes a multi-tier Java Web Application (**VProfile**) using **Docker**. 

Moving from Virtual Machines to Containers allows this application to be:
* **Portable:** "Write Once, Run Anywhere" (Dev, QA, Prod).
* **Efficient:** Lightweight with minimal resource wastage.
* **Microservices Ready:** Decoupled services running in isolated containers.

## 🏗️ Architecture

The application stack consists of 5 containers orchestrated via **Docker Compose**:

| Service | Role | Customization |
| :--- | :--- | :--- |
| **Nginx** | Load Balancer & Web Server | **Custom Dockerfile** (Custom Config) |
| **Tomcat** | Application Server | **Custom Dockerfile** (Deploys Artifact) |
| **MySQL** | Backend Database | **Custom Dockerfile** (Schema Initialization) |
| **RabbitMQ** | Message Broker | Official Image |
| **Memcached** | DB Caching | Official Image |

## 🛠️ Prerequisites

* Docker Engine installed.
* Docker Compose installed.
* Git installed.

## 🚀 How to Run

### 1. Clone the Repository
```bash
git clone [https://github.com/BhoomikaChouhan/containerized-java-app.git](https://github.com/BhoomikaChouhan/containerized-java-app.git)
cd containerized-java-app
```
### 2. Build & Run Containers
We use docker-compose to build images and start the entire stack with a single command.

```Bash

docker-compose up -d --build
```
--build: Forces building of images (Nginx, Tomcat, MySQL) from Dockerfiles.

-d: Runs containers in detached mode (background).

### 3. Verify Containers
Check if all containers are up and running:

```Bash
docker-compose ps
```
### 4. Access the Application
Open your browser and go to:

URL: http://localhost (or your VM IP)

Port: 80 (Nginx forwards request to Tomcat)
---
### 📦 Docker Workflow Used
Base Images: Pulled official images (Ubuntu/Alpine/CentOS) from Docker Hub.

Customization: Wrote Dockerfiles for Tomcat (added WAR file), Nginx (added nginx.conf), and MySQL (added db_backup.sql).

Orchestration: Defined services, networks, and volumes in docker-compose.yml.

Publish: (Optional) Images can be pushed to Docker Hub using docker push.

🛑 Stop Application
To stop and remove containers/networks:

```Bash
docker-compose down
```

# Versions
#
- JDK 21
- Maven 3 
- MySQL 8
  
Created by Bhoomika Chouhan


