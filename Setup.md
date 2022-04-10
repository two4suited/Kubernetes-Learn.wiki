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

# Kubernetes Dashboard