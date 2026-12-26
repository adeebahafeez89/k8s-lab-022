# Kubernetes + GitHub Lab

**Name:** Adeeba Hafeez  
**Roll number:** 022

## Run the project

Start Docker Desktop. Open a terminal in the `k8s-lab-022` folder and run each command in order.

```sh
docker build -t myweb:1.0 .
kind create cluster --name lab022
kind load docker-image myweb:1.0 --name lab022
kubectl apply -f k8s/
kubectl get nodes
kubectl get pods
```

Wait until the node shows `Ready` and all three Pods show `1/1` and `Running`. Forward requests from port 8083 on the laptop to port 80 of the Service.

```sh
kubectl port-forward service/web022 8083:80
```

Leave this terminal open and visit http://localhost:8083 in a browser.

In a second terminal, increase the number of Pods to four.

```sh
kubectl scale deployment web022 --replicas=4
kubectl get pods
```

Once all four Pods are running, replace `POD_NAME` with one full name from the list. Delete that Pod and check the list for a new Pod.

```sh
kubectl delete pod POD_NAME
kubectl get pods
```

## How this would run in the cloud

```text
You push code -> GitHub repository -> GitHub Actions builds the image
    -> Container registry stores the image
    -> Kubernetes cluster in the cloud (Amazon EKS, Azure AKS, Google GKE) pulls it
    -> runs 3 copies -> Users
```

1. I push my local commits to the [GitHub repository](https://github.com/adeebahafeez89/k8s-lab-022) so it has the latest version of my web page.
2. The push triggers GitHub Actions to build an image containing Nginx and my HTML file.
3. To deploy in the cloud, I would add a step to upload the built image to a container registry.
4. The nodes in the cloud Kubernetes cluster would download that image from the registry.
5. The Deployment would keep three Pods running so that each Pod serves a copy of the page.
6. When users visit the public web address, the Service would route each request to a ready Pod.

**What I do in this lab**  
I use GitHub for the code and GitHub Actions for the automatic build. On my laptop, I build the image locally and load it into my kind cluster to run the page.

**What needs a cloud account**  
I would use a cloud account to set up a managed container registry and a cloud Kubernetes cluster.
