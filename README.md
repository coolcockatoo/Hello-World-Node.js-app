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

3. Looked up tutorial to how to properly set up Dev Containers and downloaded Docker. 
https://code.visualstudio.com/docs/devcontainers/tutorial
https://docs.docker.com/desktop/

4. Added a Dev Container configuration:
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
5. Ran Dev Containers: Reopen In Container
6. Made app.js in the root folder and wrote the following code (console.log("Hello, world!");)
7. Used AI to debug the files the possible issues
8. Saved the file
9. Ran the app in terminal (node app.js)
