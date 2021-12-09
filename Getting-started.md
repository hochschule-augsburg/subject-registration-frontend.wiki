## Overview

This page explains how to configure and start the frontend step by step.

## Setup

**Note:** Make sure that you're connected to the HSA VPN!

### 0. Install dependencies

At first, the dependencies of this project need to be installed. Run `npm install` or `yarn` inside the project root folder in order to do this.

### 1. Keycloak server

Init the keycloak server with `sudo docker-compose up` (at path `subject-registration/docker`, backend repo)

 * **Note**: if the keycloak server is already initialized, you only have to start the container via `sudo docker-compose start`
 *  Use `sudo docker-compose stop` to stop the container

### 2. Backend

Start the backend: either in IntelliJ by clicking on the Start Application button or in a terminal with command `mvn spring-boot:run` (run inside project root folder)

### 3. Generate API client
In order to generate the API client, run the script `npm run apiGeneration` inside the project root folder.

* **Note:** generally, you only need to generate the client once. You should, however, re-run the script if some changes are made in backend.

### 4. Start frontend

Start the frontend with `npm run start` (run inside project root folder)