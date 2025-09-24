


Deployment of a  microservices architecture on GKE Autopilot mode in Kubernetes




GKE Autopilot → Google manages everything for you. You only care about your pods and apps. You pay for what your pods use. Less control, but very easy.

GKE Standard (Normal) → You manage the cluster nodes (VMs). More control and flexibility, but also more work. You pay for the whole node, even if it’s underused.


## **Enable Required Services**

```bash
gcloud services enable container.googleapis.com
gcloud services enable compute.googleapis.com
gcloud services enable containerregistry.googleapis.com

```

- Enabled GKE, Compute Engine, and Container Registry APIs.

---

## ** Create a GKE Autopilot Cluster**

```bash
gcloud container clusters create-auto my-autopilot-cluster \
  --region us-central1

```

- Autopilot mode manages nodes automatically.
- Cluster created and running.

---

## **Connect kubectl to Cluster**

```bash
gcloud container clusters get-credentials my-autopilot-cluster \
  --region us-central1
kubectl get nodes

```

- Configured `kubectl` to talk to your cluster.
- Verified nodes are ready.

---

## ** Deploy Microservices (Voting App)**

Navigate to the Kubernetes YAML manifests:

```bash
cd ~/example-voting-app/k8s-specifications

```

Apply deployments and services:

```bash
kubectl apply -f db-deployment.yaml
kubectl apply -f db-service.yaml
kubectl apply -f redis-deployment.yaml
kubectl apply -f redis-service.yaml
kubectl apply -f vote-deployment.yaml
kubectl apply -f vote-service.yaml
kubectl apply -f result-deployment.yaml
kubectl apply -f result-service.yaml
kubectl apply -f worker-deployment.yaml

```

- All pods deployed: `db`, `redis`, `vote`, `result`, `worker`.

---

## ** Install/Check NGINX Ingress Controller**

```bash
kubectl get pods -n ingress-nginx

```

- Ensure `ingress-nginx-controller` is running.
- (If not installed, apply the NGINX manifest.)

---

## ** Deploy Ingress Resources**

```bash
kubectl apply -f vote-ingress.yaml
kubectl apply -f result-ingress.yaml
kubectl get ingress

```

- Created path-based ingress routing for:
    - `/` → vote service
    - `/result` → result service
- Both ingresses share **the same external IP** via NGINX controller.

---

## **Access Applications**

1. Wait for external IP to appear:

```bash
kubectl get ingress --watch

```

1. Once IP appears (example: `34.68.195.79`), access in browser:

```
http://34.68.195.79/        # Voting app
http://34.68.195.79/result  # Result app

```


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bd5e8235-5c69-4423-937d-51807b8d694e" />



<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/deaa77df-332d-43af-8df9-7b958e26b980" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/824e0e52-a824-45ad-beb8-086f26c152b7" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/306c2cd6-6602-4dea-91f3-a8d6b6ec7496" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/16ba5841-f221-4e45-a894-6ecb9cb61e39" />

![WhatsApp Image 2025-09-25 at 00 37 22_a05b3458](https://github.com/user-attachments/assets/2939c702-1460-4e0a-9035-b50127c3b0d9)


