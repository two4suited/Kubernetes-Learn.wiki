# Create Structure

Create directory for source code

```
mkdir src
```

# Create Project 

Create API Project
```
cd src

dotnet new webapi --name KubeLearn.API
```
Create Web Project
```
dotnet new blazorserver --name KubeLearn.Web
```
Create Shared Models Project
```
dotnet new classlib --name KubeLearn.Shared
```
Create Solution File and Add Projects
```
dotnet new sln --name KubeLearn

dotnet sln add KubeLearn.Web 
dotnet sln add KubeLearn.Api
dotnet sln add KubeLearn.Shared 
```
Add Shared Project Reference to Web and API
```
dotnet add KubeLearn.API reference KubeLearn.Shared 
dotnet add KubeLearn.Web reference KubeLearn.Shared 
```
# Docker Desktop

[Install Docker Desktop](https://www.docker.com/products/docker-desktop/)

# Add Docker File for API and Web
```
touch Dockerfile.Web
touch Dockerfile.Api
```
[Web Dockerfile](https://github.com/two4suited/Kubernetes-Learn/blob/main/src/Dockerfile.Web)

[API Dockerfile](https://github.com/two4suited/Kubernetes-Learn/blob/main/src/Dockerfile.API)

# Debugging in VS Code Native and Docker
Make changes to [launch.json](https://github.com/two4suited/Kubernetes-Learn/blob/main/.vscode/launch.json) and [tasks.json](https://github.com/two4suited/Kubernetes-Learn/blob/main/.vscode/tasks.json) files so you can debug with and without docker

# Kubernetes Dashboard