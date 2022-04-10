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

# Tilt 
[Install Tilt](https://tilt.dev/)

Run Tilt

In project source  directory
```
tilt up
```
Create a Tilt File

## Setup Tilt to Build your docker images
I used two4suited because that is the registry namespace I will deploy too

```
docker_build('two4suited/kubelearn-api',context='.',dockerfile='src/Dockerfile.Api')
docker_build('two4suited/kubelearn-web',context='.',dockerfile='src/Dockerfile.Web')
```

You will get an error that it has no place to deploy files too

## Setup Kubernetes Deployments and Namespace
1. Create folder called kubernetes in root to hold kubernetes config files
2. Create folder for api and web
```
mkdir kubernetes
cd kubernetes
mkdir api
mkdir web
```
3. Create yaml configurations for namespace
``` 
touch namespace.yaml
```
```
kind: Namespace
apiVersion: v1
metadata:
  name: kubelearn
  labels:
    name: kubelearn
```
4. Setup API Config Files

Deployment
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapi
  namespace: kubelearn
  labels:
    app: kubelearnapp
spec: 
  replicas: 3
  selector:
    matchLabels:      
      service: webapi
  template:
    metadata:
      labels:
        app: kubelearnapp
        service: webapi
    spec:
      containers:
      - name: webapi
        image: two4suited/kubelearnapp-api
        ports:
          - containerPort: 80
            protocol: TCP
        env:
        - name: "ASPNETCORE_ENVIRONMENT"
          value: "Development"
        - name: "ASPNETCORE_FORWARDEDHEADERS_ENABLED"
          value: "true"
        - name: ASPNETCORE_URLS
          value: http://+:80
```

Service
```
apiVersion: v1
kind: Service
metadata:
  name: webapi
  namespace: kubelearn
  labels:
    app: kubelearnapp
    service: webapi
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    service: webapi
```
5. Setup Web Kubernetes Config

Deploy
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  namespace: kubelearn
  labels:
    app: kubelearnapp
spec: 
  replicas: 3
  selector:
    matchLabels:      
      service: webapp
  template:
    metadata:
      labels:
        app: kubelearnapp
        service: webapp
    spec:
      containers:
      - name: webapi
        image: two4suited/kubelearnapp-web
        ports:
          - containerPort: 80
            protocol: TCP
        env:
        - name: "ASPNETCORE_ENVIRONMENT"
          value: "Development"
        - name: "ASPNETCORE_FORWARDEDHEADERS_ENABLED"
          value: "true"
        - name: ASPNETCORE_URLS
          value: http://+:80
```

Service - Notice that the type is load balancer that will expose it outside of kubernetes
```
apiVersion: v1
kind: Service
metadata:
  name: webapp
  namespace: kubelearn
  labels:
    app: kubelearnapp
    service: webapp
spec:
  type: LoadBalancer
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    service: webapp
```

6. Final Setup of Tilt
```
k8s_yaml('../kubernetes/namespace.yaml')
docker_build('two4suited/kubelearnapp-api',context='.',dockerfile='Dockerfile.Api')
docker_build('two4suited/kubelearnapp-web',context='.',dockerfile='Dockerfile.Web')
k8s_yaml(['../kubernetes/api/deploy.yaml', '../kubernetes/api/service.yaml'])
k8s_yaml(['../kubernetes/web/deploy.yaml', '../kubernetes/web/service.yaml'])
```
# Kubernetes Dashboard

There are quite a few dashboards.  I have found this the easiest to config and use.  

[Octant](https://github.com/vmware-tanzu/octant?ref=thechiefio)

