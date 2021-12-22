## Overview

Welcome to the wiki of the frontend repository of the HSA subject registration project!

* **Getting started:** See this [page](https://github.com/hsa-projects/subject-registration-frontend/wiki/Getting-started) if you want to know how to setup the frontend in detail.
* **Keycloak server configuration:** See this [page](https://github.com/hsa-projects/subject-registration-frontend/wiki/Keycloak-server-configuration) if you need information on how to configure the keycloak server.
* **Troubleshooting:** Go [here](https://github.com/hsa-projects/subject-registration-frontend/wiki/Troubleshooting) if you need help resolving some issues.

## To Dos

* Working backend commit: `feat/authconverter` hash 2bb0287b84cb424579fb93b2265623c509d479c1
* dev dependency `customize-cra` not needed anymore?

## Project structure

* `./github/workflows`: files relevant for the github pipeline
* `docker`: contains the Dockerfile which is used to deploy the project to the github pipline
* `keycloak/hsa-theme/login`: contains a custom keycloak login theme that can be used to deploy it to the keycloak server
* `public`: contains the `keycloak.json` file for the keycloak server configuration
* `src`: contains the actual source code of this project

## Links

This section contains some useful links during development.

### Links to the different components (e.g. frontend)

* Frontend: http://localhost:3000/
* Keycloak console: http://localhost:8080/auth (login with username `admin` and password `kcwpf`)
* Backend SwaggerUI: http://localhost:9090/swagger-ui.html

### General links
* Confluence page: https://confluence.informatik.hs-augsburg.de/pages/viewpage.action?pageId=48103874
* keycloak js docs: https://github.com/keycloak/keycloak-documentation/blob/master/securing_apps/topics/oidc/javascript-adapter.adoc
