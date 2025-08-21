
---

## ⚡ Features Demonstrated

1. **Cluster Setup & IaC**
   - `eksctl` creates managed EKS nodes with spot instances
   - Properly labeled nodes for autoscaler

2. **Kubernetes Resource Management**
   - Deployment, Service, ConfigMap, Secret
   - Ingress with AWS ALB for traffic routing
   - Horizontal Pod Autoscaler (HPA) for dynamic scaling

3. **CI/CD Pipeline**
   - GitHub Actions workflow: build → push Docker image → deploy to EKS
   - Demonstrates end-to-end automation

4. **Health & Readiness**
   - Liveness & readiness probes for Pods
   - `/healthz` endpoint tested locally or on cluster

---

## 📌 Quick Local Test

You can run the Node.js app locally without Kubernetes:

```bash
cd app
docker build -t hello-api:latest .
docker run -p 3000:3000 hello-api:latest
curl http://localhost:3000
curl http://localhost:3000/healthz
