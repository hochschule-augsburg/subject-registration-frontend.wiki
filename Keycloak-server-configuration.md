## Overview 

This page explains how to configure the keycloak server. 

The keycloak server can be reached by visiting http://localhost:8080/auth. Login with username `admin` and password `kcwpf`.

## Synchronize HSA users

Usually, the synchronization is done automatically. In order to do this manually, go to "User Federation" and then click on the button "Synchronize all users".

## Join wpf specific groups

To access all APIs, you need to join the `wpf-admin` group (else you get error code 403). See screenshot below to find out how to do this:

![image](https://user-images.githubusercontent.com/83591066/144626529-4eac0a42-1f2e-4630-b034-3cfe9973ddb4.png)

## Access keycloak files inside docker container

### Preconditions

Once the container is running, run `sudo docker ps` in a terminal and copy the ID of the container.

### Copy files from/to the container/host

From host to the container:

`sudo docker cp /path/to/host/files <container-ID>:/path/inside/container/`

From container to the host:

`sudo docker cp <container-ID>:/path/inside/container/ /path/to/host/files`

### Open bash shell inside container

`sudo docker exec -it <container-ID> bin/bash`

## Insert themes manually into keycloak server

In order to insert custom themes manually into the keycloak server, you can edit under `keycloak > volumes` in the `docker-compse.yml` file (path `subject-registration/docker`):

`- "/path/to/subject-registration-frontend/keycloak/hsa-theme/:/opt/jboss/keycloak/themes/hsa-theme"`

### Edit restart docker container option

This is especially useful when you start the keycloak and backend server at the same time. It might happen that the initialization of the backend server is faster than the keycloak server. This causes the backend initialization to fail. To address this issue, add `restart: always` at the backend docker container in the `docker-compse.yml` file under `subject-registration/docker`.