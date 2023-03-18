# Setting Up Development Env

This guide will help you setup the development environment for both the app and the backend:<br>

## App:
WIP

## Backend:

### Requisites:
* VSCode (_1_)
* [Dev Containers Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
* [Docker Desktop](https://www.docker.com/products/docker-desktop/)

### Setup Steps (_2_) 
1. Duplicate `.env.example` and name it `.env`
2. Click `F1` and type `>Dev Containers: open Folder in Container`.
3. After clicking on that option, select the folder in which the code exists. The first time might take a few minutes, please be patient.
4. To access the console/logs of the backend service, open an external CMD/Terminal instance and run `docker logs -f container_name` (_3_).
5. You can now work on the code and use git with no issues!

### Remarks:
* (_1_): Please note that this guide guarantees this setup works on VSCode. Any other used editor will be supported based on your usecase.
* (_2_): This guide assumes you have already cloned the repository and have the folder open in VSC.
* (_3_): To find your targeted container name, you can use the command `docker ps`