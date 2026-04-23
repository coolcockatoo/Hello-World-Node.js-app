# References:
https://containers.dev/
https://code.visualstudio.com/docs/devcontainers/containers
# Pre requisites:
Install Docker https://docs.docker.com/desktop/
Install VS Code: https://code.visualstudio.com/
Download Dev Containers extenstion in Visual Studio Code
# Steps
1. Created folder called hello-node
2. Opened folder in VS Code
3. Added .devcontainer/devcontainer.json
{
	"name": "Untitled Node.js project",
	"build": {
		"dockerfile": "Dockerfile"
	},
  "remoteUser": "node"
}
4. Ran Dev Containers: Reopen In Container
5. Made app.js in the root folder (console.log("Hello, world!");)
6. Saved the file
7. Ran the app in terminal (node app.js)
