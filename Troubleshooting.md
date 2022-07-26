## Troubleshooting


### DB setup:
- Error: (existing docker container running on port): <br>
```docker: Error response from daemon: driver failed programming external connectivity on endpoint <OrgPrefix> (dab166b05de901549171b5878cdf4e55d0756346773cde69487397918379ddea): Bind for 0.0.0.0:1444 failed: port is already allocated.```
  - Solution: You probably already have a docker container running, which uses the same port as the one that is currently attempted to be setup. You can either pause the existing container (and remove if you wish, and there is nothing important in it) using docker desktop, or run the following commands.
    - ```docker container ls``` - Lists your running containers.
    - ```docker stop <name of running container listed from previous ls command>``` - stops the running container, which you will still be able to restart later, as long as you don't remove it.
  - Alternatively, if you don't need to have other containers running you can just stop all running containers using ```docker kill $(docker ps -q)```. Which will stop, but not remove all running containers.


### Used SDK version not installed
- Problem: The version defined in global.json in the root of the project is not installed on the computer.
  - Solution: Install the SDK from https://dotnet.microsoft.com/en-us/download/dotnet.
  - Alternative: Run the command ```./dotnet-install.ps1 -Version 6.0.203 -InstallDir "C:/Program Files/dotnet"``` from the root of the project in an admin CLI (Check that the version to install is the one defined in global.json and ensure that you update the installDir accordingly if you have a custom path for dotnet SDKs).


### Docker container problems
- Problem: The name of the container is already in use.
  - Solution: This is most likely from running the same command earlier. In that case either modify the name in the command located in the root projects package.json, or, in the project root, run the CLI command ```npm run mail-recreate``` (for mail server) or ```npm run db-recreate``` (for database).
- Problem: A port the container wants to use is used by another process.
  - Solution: This is most likely because you have another container running, which uses one or more ports that are the same as the ones to be used by the container you are trying to setup. If you don't have anything important running on the containers, and only need to use docker for this project, simply stop all running containers using the command ```docker kill $(docker ps -q)```. Alternatively manually stop the containers using either CLI commands or docker desktop.