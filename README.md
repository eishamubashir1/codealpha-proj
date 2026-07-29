# Task 4: Web Server using Docker

This repository contains the step-by-step implementation for deploying and managing a lightweight **Nginx Web Server** inside a Docker container.

---

## 📋 Project Overview
- **Base Image:** Nginx (Alpine Linux variant)
- **Container Port:** 80 (Mapped to Host Port 8080)
- **Core Concepts:** Dockerfile creation, image building, container lifecycle management, logs monitoring, and container troubleshooting.

---

## 📁 Repository Structure
```text
.
├── Dockerfile        # Docker configuration file
├── index.html        # Custom web page content
└── README.md         # Detailed project documentation
```

---

## 🚀 Step-by-Step Implementation

### Step 1: Clone & Project Setup
Clone this repository (or initialize your directory) and navigate into the project folder:
```bash
git clone https://github.com/<YOUR-USERNAME>/docker-web-server.git
cd docker-web-server
```

### Step 2: Create Web Page Content (`index.html`)
Create a custom index page:
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Docker Web Server</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 100px;
            background-color: #f0f2f5;
        }
        h1 { color: #007bff; }
    </style>
</head>
<body>
    <h1>Web Server Deployed Successfully!</h1>
    <p>Running inside a Docker Container.</p>
</body>
</html>
```

### Step 3: Write the Dockerfile (`Dockerfile`)
Define the Docker instructions to build the web server image:
```dockerfile
# Use lightweight Nginx Alpine base image
FROM nginx:alpine

# Copy custom HTML page to Nginx default html folder
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80 inside the container
EXPOSE 80
```

### Step 4: Build the Docker Image
Build the Docker image tagged as `my-nginx-server`:
```bash
docker build -t my-nginx-server .
```

### Step 5: Run the Docker Container
Launch the container in detached mode (`-d`) mapping host port `8080` to container port `80`:
```bash
docker run -d -p 8080:80 --name web_container my-nginx-server
```

Access the application in your browser at:  
👉 **`http://localhost:8082`**

---

## 🛠️ Lifecycle Management & Monitoring

### 1. Check Running Containers
```bash
docker ps
```

### 2. View Container Health & Logs (Monitoring)
```bash
docker logs web_container
```

### 3. Container Interactive Shell (Troubleshooting)
Access the running container's shell to inspect internal files:
```bash
docker exec -it web_container sh
```

### 4. Stop and Restart Container
```bash
# Stop container
docker stop web_container

# Restart container
docker start web_container
```

---

## 📤 Git & GitHub Workflow

Push your complete project to GitHub using the following steps:

```bash
# Initialize local repository (if not already done)
git init

# Add remote origin
git remote add origin https://github.com/<YOUR-USERNAME>/docker-web-server.git

# Stage files
git add .

# Commit changes
git commit -m "Task 4: Complete Web Server using Docker deployment"

# Set branch name and push to main
git branch -M main
git push -u origin main
```

---
*Created as part of the Docker Containerization Assignment/Task.*
