# References:
https://containers.dev/
https://code.visualstudio.com/docs/devcontainers/containers
https://code.visualstudio.com/docs/devcontainers/tutorial
# Pre requisites:
Install Docker https://docs.docker.com/desktop/
Install VS Code: https://code.visualstudio.com/
Download Dev Containers extenstion in Visual Studio Code
# Steps

1. Created a project folder named `hello-node`.

2. Opened the folder in Visual Studio Code.

3. Added a Dev Container configuration:
   - Created a `.devcontainer` folder
   - Added a `devcontainer.json` file with the following configuration:

   ```json
   {
     "name": "Node.js Dev Container",
     "build": {
       "dockerfile": "Dockerfile"
     },
     "remoteUser": "node"
   }
4. Ran Dev Containers: Reopen In Container
5. Made app.js in the root folder and wrote the following code (console.log("Hello, world!");)
6. Saved the file
7. Ran the app in terminal (node app.js)
