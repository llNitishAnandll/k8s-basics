# k8s-basics

My first Kubernetes projects, run locally on minikube in WSL2.

| Task | What it covers |
|---|---|
| 0. Setup | Installing kubectl and minikube, and getting a cluster working behind Zscaler |
| 1. Deployment | Running Nginx with 3 replicas, self-healing and scaling |
| 2. Service | Giving the pods one stable address with a NodePort Service |

## Tools

| Tool | What it is |
|---|---|
| **minikube** | A local Kubernetes cluster. With the Docker driver, the whole cluster runs as one Docker container |
| **kubectl** | The command-line tool for talking to any Kubernetes cluster (minikube, EKS or anything else) |

I picked minikube over kind because `minikube service` and `minikube dashboard` make it easier to reach apps from a laptop. `kubectl` works the same on both.

---

## Task 0: Setup

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
rm minikube-linux-amd64

# start a cluster (Docker Desktop must be running)
minikube start --driver=docker
kubectl get nodes
```

### Troubleshooting: node stuck on `NotReady` behind Zscaler

**Symptom:** after 7 minutes the node was still `NotReady`.

**Investigation:**

```bash
kubectl describe node minikube | grep -i ready
# container runtime network not ready ... cni plugin not initialized

kubectl get pods -n kube-system
# kindnet    0/1   ImagePullBackOff
# coredns    0/1   Pending

kubectl describe pod -n kube-system -l app=kindnet | tail -15
# tls: failed to verify certificate: x509: certificate signed by unknown authority
```

The chain was:

```
kindnet can't pull its image
   → no network plugin (CNI)
   → node stays NotReady
   → coredns and storage-provisioner stay Pending
```

**Cause:** the corporate network uses **Zscaler**, which intercepts HTTPS and re-signs it with its own certificate:

```bash
openssl s_client -connect registry-1.docker.io:443 -showcerts </dev/null 2>/dev/null | grep issuer
# issuer=... O = Zscaler Inc. ... CN = "Zscaler Intermediate Root CA ..."
```

Windows, and Docker Desktop through it, trusts the Zscaler certificate. The minikube node is a fresh Linux system that doesn't, so every image pull inside the cluster failed.

**Fix:** export the **Zscaler Root CA** from the Windows certificate store (`certmgr.msc` → Trusted Root Certification Authorities, exported as Base-64 X.509) and give it to minikube:

```bash
minikube delete
mkdir -p ~/.minikube/certs
cp /mnt/c/Users/<me>/Downloads/zscaler-root.cer ~/.minikube/certs/zscaler-root.pem
minikube start --driver=docker --embed-certs
kubectl get nodes -w     # Ready after 40 seconds
```

minikube installs any certificate in `~/.minikube/certs/` into the cluster. This doesn't bypass anything. It gives the cluster the same certificate the laptop already trusts. The same `x509: certificate signed by unknown authority` error can appear with pip, the AWS CLI or Terraform on this network, for the same reason.

### The cluster's own components

```bash
kubectl get pods -n kube-system
```

| Pod | Job |
|---|---|
| `kube-apiserver` | The front door. Every `kubectl` command talks to it |
| `etcd` | The database holding the state of the cluster |
| `kube-scheduler` | Decides which node each new pod runs on |
| `kube-controller-manager` | Keeps the cluster matching what was asked for |
| `kube-proxy` | Service networking |
| `coredns` | DNS inside the cluster |
| `kindnet` | The network plugin that gives every pod an IP |
| `storage-provisioner` | Creates storage when apps ask for volumes |

---

## Task 1: Deployment

`nginx-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 5
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.31.11-alpine-slim
        ports:
        - containerPort: 80
```

- `selector.matchLabels` and `template.metadata.labels` must match. The Deployment finds its pods by label.
- A Deployment creates a **ReplicaSet**, and the ReplicaSet creates the **pods**. The pod names show this: `nginx-deployment-6d49864d46-mgdfr` is the Deployment name, the ReplicaSet ID and a random pod ID.

```bash
kubectl apply -f nginx-deployment.yaml
kubectl get deployment
kubectl get pods
```

### Self-healing

```bash
kubectl delete pod nginx-deployment-6d49864d46-mgdfr
kubectl get pods
```

```
nginx-deployment-6d49864d46-mjrrv   Running   51s
nginx-deployment-6d49864d46-wqfbv   Running   6s    ← new pod
nginx-deployment-6d49864d46-xxj4b   Running   51s
```

The ReplicaSet's controller saw 2 pods where 3 were wanted, and created a new one within seconds. This loop of comparing the **wanted** state with the **actual** state and fixing the difference is called **reconciliation**. It runs all the time and is the core of how Kubernetes works.

### Scaling

Changing `replicas: 3` to `5` in the file and re-applying added two pods and left the existing three alone. Kubernetes is **declarative**: the file describes the end state, and Kubernetes works out the changes needed to reach it.

---

## Task 2: Service

Each pod has its own private IP, and that IP changes whenever the pod is replaced. A **Service** gives the pods one stable address and spreads traffic across them.

`nginx-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  type: NodePort
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
      nodePort: 30080
```

| Field | Meaning |
|---|---|
| `selector: app: nginx` | Send traffic to every pod with this label |
| `nodePort: 30080` | The port on the node, reachable from outside the cluster |
| `port: 80` | The Service's own port inside the cluster |
| `targetPort: 80` | The port on the pod where Nginx listens |

| Type | Reachable from |
|---|---|
| `ClusterIP` (default) | Only inside the cluster |
| `NodePort` | Outside too, on a port between 30000 and 32767 |
| `LoadBalancer` | The cloud provider creates a real load balancer (used on EKS) |

```bash
kubectl apply -f nginx-service.yaml
kubectl get service
# nginx-service   NodePort   10.108.233.218   80:30080/TCP

kubectl get endpointslices -l kubernetes.io/service-name=nginx-service
# 10.244.0.3, 10.244.0.4, 10.244.0.6 + 2 more   ← one IP per pod
```

### Reaching it from the laptop

With the Docker driver on WSL, the laptop can't reach the minikube node's network directly, so a tunnel is needed:

```bash
minikube service nginx-service --url     # keep this terminal open
# http://127.0.0.1:34481

curl http://127.0.0.1:34481 | grep title
# <title>Welcome to nginx!</title>
```

The tunnel port is random and changes every run. For a fixed local port, this works on any cluster:

```bash
kubectl port-forward service/nginx-service 8081:80
# then browse to http://localhost:8081
```

On real servers the NodePort is reachable directly at `<node-IP>:30080`, and on EKS a `LoadBalancer` Service gets a public address.

### Surviving pod changes

After deleting a pod, `curl` still returned the Nginx page, and the endpoints changed from `10.244.0.3, .4, .6 ...` to `10.244.0.6, .7, .8 ...`. The deleted pod's IP was dropped and the replacement's IP added, because the replacement had the same `app: nginx` label. Only pods that are **Ready** receive traffic.

### Troubleshooting: Nginx on port 80 that wasn't Kubernetes

**Symptom:** `localhost:80` showed the Nginx welcome page before any Service existed.

**Investigation:**

```bash
sudo ss -tulnp | grep -E ":80 "
# 0.0.0.0:80   users:(("nginx",pid=14001,...))
```

It was Nginx installed directly in WSL by an earlier lab, running as a systemd service. Pods inside the cluster can't be reached from the laptop without a Service or a port-forward.

**Fix:**

```bash
sudo systemctl stop nginx
sudo systemctl disable nginx
```

---

## What I learned

- **minikube** runs a whole Kubernetes cluster inside a Docker container. **kubectl** talks to any cluster.
- On a corporate network, `x509: certificate signed by unknown authority` means HTTPS inspection. The fix is to trust the company's root certificate, not to disable verification.
- A Deployment manages a ReplicaSet, which manages the pods.
- **Labels and selectors** are how Kubernetes objects find each other. A Deployment finds its pods by label, and so does a Service.
- **Self-healing** and **scaling** come from reconciliation: the wanted state in the YAML versus the actual state in the cluster.
- Pods have private IPs that change. A **Service** provides a stable address and only sends traffic to Ready pods.
- `minikube service --url` is a laptop-only tunnel. `kubectl port-forward` works everywhere.
- When something works unexpectedly, check what's actually listening (`ss -tulnp`, `netstat`).
