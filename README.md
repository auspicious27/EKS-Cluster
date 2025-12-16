# Auto-Scaling Web Application on Amazon EKS

A complete guide to deploy an auto-scaling web application on Amazon EKS with automatic pod and node scaling.

## What You'll Experience

- ✅ Public web endpoint running on EKS
- ✅ Traffic distributed across multiple pods
- ✅ Pods automatically scale based on CPU
- ✅ EKS worker nodes automatically scale
- ✅ Deleting a pod triggers automatic recovery

## Architecture

```
Browser
  ↓
AWS LoadBalancer Service
  ↓
Kubernetes Service
  ↓
Multiple Pods (auto-scaled)
  ↓
EKS Managed Node Group (auto-scaled)
```

## Prerequisites

- AWS CLI configured
- `eksctl` installed
- `kubectl` installed
- AWS account with appropriate permissions

## Step 1: Create EKS Cluster

```bash
eksctl create cluster \
  --name my-eks-demo \
  --region us-east-1 \
  --nodegroup-name demo-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 5 \
  --managed
```

**Verify cluster access:**
```bash
kubectl get nodes
```

Expected: Nodes in Ready state

## Step 2: Application Choice (Validated)

We use the official Kubernetes HPA demo image:

**Image:** `registry.k8s.io/hpa-example`

**Why this image:**
- ✅ Exposes HTTP traffic
- ✅ CPU usage increases under load
- ✅ Official Kubernetes example
- ✅ Designed specifically for HPA demos

## Step 3: Deploy the Application

Create `app-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "200m"
          limits:
            cpu: "500m"
```

**Apply deployment:**
```bash
kubectl apply -f app-deployment.yaml
kubectl get pods -w
```

## Step 4: Expose Application to Internet

Create `app-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 80
```

**Apply service:**
```bash
kubectl apply -f app-service.yaml
kubectl get svc
```

Wait until `EXTERNAL-IP` is assigned, then open it in a browser.

## Step 5: Core Kubernetes Commands (Live)

```bash
# Check deployments
kubectl get deployments

# Check pods with details
kubectl get pods -o wide

# Describe a pod
kubectl describe pod <pod-name>

# View pod logs
kubectl logs <pod-name>
```

**Key observations:**
- Pods run on different nodes
- Service load-balances traffic

## Step 6: Install Metrics Server (Required for HPA)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Wait 1-2 minutes, then verify:
```bash
kubectl top pods
kubectl top nodes
```

If metrics are visible, proceed.

## Step 7: Configure Horizontal Pod Autoscaler

```bash
kubectl autoscale deployment my-app \
  --cpu-percent=50 \
  --min=2 \
  --max=10
```

**Verify HPA:**
```bash
kubectl get hpa
```

Expected: TARGET CPU initially below threshold

## Step 8: Generate Load (Triggers Scaling)

**Start load generator:**
```bash
kubectl run load-generator \
  --image=busybox \
  --rm -it -- /bin/sh
```

**Inside the pod, run:**
```bash
while true; do wget -q -O- http://my-app-service; done
```

**In another terminal, watch scaling:**
```bash
kubectl get pods -w
kubectl get hpa -w
```

**Expected:**
- CPU usage increases
- Replica count increases automatically

## Step 9: Node Auto Scaling (EKS Managed Node Group)

Watch nodes:
```bash
kubectl get nodes -w
```

**Expected behavior:**
- When pod scheduling requires more capacity
- EKS adds new EC2 worker nodes automatically

**This works because:**
- Node group min/max was configured in eksctl
- Cluster Autoscaler is installed by eksctl by default

## Step 10: Self-Healing Demonstration

**Delete a running pod:**
```bash
kubectl delete pod <pod-name>
```

**Observe:**
```bash
kubectl get pods
```

Expected: Kubernetes immediately creates a replacement pod

## Key Concepts Explained Simply

### Deployment
Manages desired number of replicas. Ensures your application always has the specified number of running pods.

### Service
Provides load balancing and stable networking. Routes traffic to pods and gives your application a consistent endpoint.

### HPA (Horizontal Pod Autoscaler)
Scales pods based on CPU metrics. Automatically increases or decreases the number of pods based on resource usage.

### Node Group
Scales EC2 infrastructure automatically. When pods need more resources, EKS automatically adds new worker nodes.

### Self-Healing
Ensures desired state is always maintained. If a pod crashes or is deleted, Kubernetes immediately creates a replacement.

## Cleanup

```bash
# Delete cluster
eksctl delete cluster --name my-eks-demo --region us-east-1

# Or delete resources individually
kubectl delete deployment my-app
kubectl delete service my-app-service
kubectl delete hpa my-app
```

## Troubleshooting

**Pods not starting:**
```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

**HPA not working:**
```bash
kubectl get hpa
kubectl top pods
```

**Service not getting external IP:**
```bash
kubectl get svc
kubectl describe svc my-app-service
```

## Closing Statement

This demonstration shows how real production systems scale applications and infrastructure automatically using Amazon EKS and Kubernetes primitives. You've seen:

- ✅ Automatic pod scaling based on CPU usage
- ✅ Automatic node scaling when capacity is needed
- ✅ Self-healing capabilities
- ✅ Load balancing across multiple pods
- ✅ Production-ready architecture patterns

---

**Note**: This demonstration shows how real production systems scale applications and infrastructure automatically using Amazon EKS and Kubernetes primitives.

