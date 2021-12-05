This page explains how to configure and start the frontend.

## Setup

**Note:** Make sure that you're connected to the HSA VPN!

1. Init the keycloak server with `sudo docker-compose up` (at path `subject-registration/docker`, backend repo)
    - **Note**: if the keycloak server is already initialized, you only have to start the container via `sudo docker-compose start`
    - Use `sudo docker-compose stop` to stop the container
    - Also make sure that you're connected to the HSA VPN if you connect to the HSA keycloak realm
2. Start the backend: either in IntelliJ by clicking on the Start Application button or in a terminal with command `mvn spring-boot:run` (run inside project root folder)
3. Generate API client with openAPI: in order to generate the API client, run the script `npm run apiGeneration` inside the project root folder.
4. Start the frontend with `npm run start` (run inside project root folder)