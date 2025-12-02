# Deployment Instructions for EIMS Application
## 1.	Prerequisites
    Before starting, make sure the target server has:
    1.	Docker Engine installed:  docker –version
    2.	Docker Compose V2 installed (CLI plugin): docker compose version
    3.	Access to Harbor Registry (registry.kra.go.ke) with credentials.
    4.	Ports available on the server:
    •	Backend: 8080 -> 8441
    •	Frontend: 3000 -> 80                
    •	MySQL: 3306

## 2.	Directory Structure
    On your server, create a deployment directory:
    mkdir -p /opt/eims/config
    cd /opt/eims

    /opt/eims/config/ – place configuration files here
    docker-compose.yml – will live in /opt/eims/

## 3.	Configuration Files
    1.	Backend: application.yml:
          Create /opt/eims/config/application.yml with content
    2.	Frontend: env.js
    Create /opt/eims/config/env.js:

## 4.	Docker Compose File
Create /opt/eims/docker-compose.yml:
⚠️ IMPORTANT: Replace EXTERNAL_DB_HOST with the actual database host provided by your database administrator.
    services:

      backend:
        image: registry.kra.go.ke/eims/eims-backend:latest
        container_name: eims-backend
        restart: always
        ports:
          - "8080:8441"
        environment:
          # Replace 'EXTERNAL_DB_HOST' with the actual database host they provide
          SPRING_DATASOURCE_URL: jdbc:mysql://EXTERNAL_DB_HOST:3306/eims
          SPRING_DATASOURCE_USERNAME: ktms
          SPRING_DATASOURCE_PASSWORD: Ktms@2024
        volumes:
          - ./config/application.yml:/app/config/application.yml:ro
        networks:
          - eims-net

      frontend:
        image: registry.kra.go.ke/eims/eims-client:latest
        container_name: eims-frontend
        restart: always
        ports:
          - "3000:80"
        environment:
          API_URL: "http://backend:8441"
        depends_on:
          - backend
        volumes:
          - ./config/env.js:/usr/share/nginx/html/assets/config.js:ro
        networks:
          - eims-net

    networks:
      eims-net:

## 5.	Login to Harbor Registry
  Before deploying, log in to your Harbor registry: docker login registry.kra.go.ke
  Enter your username and password. You should see: Login Succeeded

## 6.	Deploy the Stack
  From /opt/eims/ run:
  docker compose up –d
  •	-d runs in detached mode.
  •	Compose will create the containers, networks, and volumes as defined.


## 7.	Verify Deployment
    Check container status: docker compose ps
