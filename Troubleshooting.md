## Overview

If you've come across some difficulties during setup/development, changes are that the solution to your issue can be found here!

## Clear docker container installation

Sometimes, deleting everything then reinstalling can help. Below are some steps you need to type in a terminal to reinstall docker containers and volumes:

1. Stopping all containers using `sudo docker-compose down`
2. Delete all containers using `sudo docker rm -f $(sudo docker ps -a -q)`
3. Delete all volumes using `sudo docker volume rm $(sudo docker volume ls -q)`
4. Restart containers using `sudo docker-compose up`


## Issue: docker container initialization times out 

This usually happens when the following line is printed:

`
keycloak | 16:54:00,802 INFO [org.jboss.as.clustering.infinispan] (ServerService Thread Pool -- 65) WFLYCLINF0002: Started authorizationRevisions cache from keycloak container
`

The process stops and automatically times out after 300 seconds (5 min).

To avoid this issue, the timeout should be extended to e.g. 3600 seconds.
Insert the following line in `subject-registration/docker/keycloak.env` (put under `KEYCLOAK_IMPORT`):

`JAVA_TOOLS_OPTS: -Djboss.as.management.blocking.timeout=3600`

Run `sudo docker-compose down` and then `sudo docker-compose up` again. Now it should work!

## Error: cross origin blocked (CORS header ‘Access-Control-Allow-Origin’ missing)

This error could be caused by multiple reasons:

### Keycloak client WebOrigins settings not configured properly

If the setting is not configured properly, then wouldn't be able to get access tokens and your browser would tell you that fetching resources from the keycloak doesn't work because Cross Origin is disabled.

In order to fix this, navigate to the keycloak client `wpf-rest-api` and allow all web origins by inserting `*` to the WebOrigins setting.

### CORS blocked from backend side

This error can be usually seen when you're not able to fetch data from backend due to the fact that Cross Origin is disabled in backend.

To enable CORS in backend, you need to edit a specific file from the backend source code.

* Go to `src/main/java/de/hochschule/augsburg/security/SecurityConfig.java`
* Remove `http.csrf().disable();`
* Add `http.cors();`

### Error "Timeout when waiting for 3rd party check iframe message"

This could happen if you change the authentication link to something other than `http://localhost:8080/auth` in `public/keycloak.json`. The server might not be responsive that time. Try to change it to localhost to see if it works there.