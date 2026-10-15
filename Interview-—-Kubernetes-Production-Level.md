**What is Kubernetes?**
Kubernetes is an open-source container orchestration tool.
It helps us deploy, manage, and scale containerized applications.
It can restart failed containers, maintain the required number of application replicas, and distribute workloads across servers.
It makes application management easier, especially in production environments.

Memory trick: O-D-M-S-R — Open source container orchestration tool, Deploy, Manage, Scale, Recover.

ex: Imagine you have 100 containers running your application. You need to start them, restart failed containers, scale them when traffic increases, and manage them across multiple servers.
Doing all this manually is difficult.
**Kubernetes automates this work.**

** What is a container?**
A container is a lightweight, isolated environment that runs an application along with the files, libraries, and dependencies it needs.

ex: Imagine your application needs Python, some libraries, and configuration files. A container packages the application and its dependencies so it can run consistently in different environments.

Imagine a lunchbox 🍱:
Lunchbox = Container
Food inside = Application
Ingredients = Libraries and dependencies
You pack everything needed together, making it easier to carry and use elsewhere.

Your Application Code
         |
      Dockerfile
         |
   Build Docker Image
         |
  Store Image in Registry
         |
      Kubernetes
         |
   Runs and Manages Pods
         |
  Your Application Running
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/3e72e8ec-cba0-4e71-8d9a-f427fbb26c2f" />

Your end-to-end DevOps workflow

Python — write the application.
Dockerfile — define how to package the app.
Docker — build the image and test the container.
Docker Hub — store the image in a registry.
Kubernetes Deployment — declare two application replicas.
Pods and container runtime — run the application containers.
Kubernetes Service — provide a stable internal endpoint.
kubectl — inspect, deploy, and troubleshoot the application.

Example:
I created a simple Python web application and containerized it using Docker. I wrote a Dockerfile, built the Docker image, tested it locally, and pushed it to Docker Hub.
Then I created a Kubernetes Deployment with two replicas and a Service to provide stable access to the application.
Kubernetes pulled the image and started the application in Pods. I verified the deployment using kubectl and tested self-healing by deleting a Pod and observing Kubernetes create a replacement.
This project helped me understand the complete flow from application code to a running application in Kubernetes.
