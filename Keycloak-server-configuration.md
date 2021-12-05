## Overview 

This page explains how to configure the keycloak server. 

The keycloak server can be reached by visiting http://localhost:8080/auth. Login with username `admin` and password `kcwpf`.

## Synchronize HSA users

Usually, the synchronization is done automatically. In order to do this manually, go to "User Federation" and then click on the button "Synchronize all users".

## Join wpf specific groups

To access all APIs, you need to join the `wpf-admin` group (else you get error code 403). See screenshot below to find out how to do this:

![image](https://user-images.githubusercontent.com/83591066/144626529-4eac0a42-1f2e-4630-b034-3cfe9973ddb4.png)