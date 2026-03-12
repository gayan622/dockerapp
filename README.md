# DockerApp: Node.js & PHP Apps with CI/CD

This project contains **two Dockerized apps**:

- **Node.js App** – runs on port 3000 inside Docker, mapped to 3001 on host
- **PHP App** – runs on port 80 inside Docker, mapped to 8080 on host

It includes a **GitHub Actions CI/CD workflow** using a **self-hosted runner** on AlmaLinux for automatic deployments.

---

## Project Structure
projects/
├─ node-app/
│ ├─ Dockerfile
│ ├─ index.js
│ └─ package.json
├─ php-app/
│ ├─ Dockerfile
│ └─ index.php
├─ docker-compose.yml
├─ server-test/
│ ├─ app.js
│ ├─ config.json
│ └─ readme.md
└─ .github/workflows/
└─ deploy.yml


---

## Node.js App

**index.js**


const http = require('http');

const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end('NodeJS App Running!');
});

server.listen(3000, '0.0.0.0', () => {
  console.log('Server running on port 3000');
});

---

** Dockerfile ** 
FROM node:20-alpine
WORKDIR /app
COPY package.json .
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "index.js"]


## PHP App

** index.php ** 

<?php
echo "PHP App Running!";
?>

** Dockerfile ** 

FROM php:8.2-apache
COPY . /var/www/html/
EXPOSE 80


##  Docker Compose

**docker-compose.yml: ** 

version: '3.9'

services:
  nodeapp:
    build: ./node-app
    ports:
      - "3001:3000"
    restart: unless-stopped

  phpapp:
    build: ./php-app
    ports:
      - "8080:80"
    restart: unless-stopped
	
	
## GitHub CI/CD Workflow

** .github/workflows/deploy.yml:** 

name: Deploy Apps

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: self-hosted

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Docker Build
        run: |
          cd ~/projects
          docker-compose down
          docker-compose build
          docker-compose up -d
		  
		  
## Self-Hosted Runner Setup

** On AlmaLinux:** 

mkdir ~/actions-runner
cd ~/actions-runner
curl -O -L https://github.com/actions/runner/releases/download/v2.332.0/actions-runner-linux-x64-2.332.0.tar.gz
tar xzf actions-runner-linux-x64-2.332.0.tar.gz
./config.sh --url https://github.com/gayan622/dockerapp --token <YOUR_TOKEN>
./run.sh

## Keep the runner running in the terminal or in a tmux/screen session.

## Firewall & Ports

** Open ports for external access:** 

sudo firewall-cmd --permanent --add-port=3001/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
Testing Apps Locally

Node.js: http://localhost:3001

PHP: http://localhost:8080

** From another computer on the LAN:** 
curl http://192.168.31.149:3001
curl http://192.168.31.149:8080
Next Steps

## Setup Cloudflare Tunnel to access apps publicly:

node.gcronline.lk → Node.js app
php.gcronline.lk  → PHP app

## Add monitoring or notifications in GitHub Actions.

Enable SSL via Cloudflare or Let’s Encrypt.

## Author
Gayan Rasika
GitHub Repository


---

## To save and push it:

```bash
cd ~/projects
nano README.md  # paste the above content
git add README.md
git commit -m "Add full project README"
git push
