# Kubecost

- Purpose: Real-time Kubernetes cost monitoring, optimization, and governance.
- Relationship to OpenCost: Kubecost is the original full-featured product; OpenCost is the open-source specification & core engine donated to CNCF.
- Features:
  - Cost allocation by namespace, deployment, service, label, etc.
  - Integration with AWS, Azure, GCP billing data.
  - Optimization recommendations (e.g., rightsizing, unused resources).
  - Budget alerts & policy enforcement.
  - Historical spend analysis.
- Strengths:
  - Production-grade UI and advanced analytics (beyond OpenCost).
  - Enterprise support and integrations with FinOps workflows.
- Limitations:
  - Full feature set requires a paid subscription.
  - Kubernetes-focused — doesn’t directly handle non-K8s cloud resources.

- Use Case: Ideal for organizations running large-scale Kubernetes in production and needing both cost visibility and proactive optimization.

## [Install](https://www.kubecost.com/install#show-instructions)

create cloud integration secrets

```yaml
kubectl create ns kubecost
kubectl -n kubecost create secret generic cloud-integration --from-file=./k8s/cloud-integration.json
kubectl -n kubecost create secret generic cloud-service-key --from-file=./k8s/cloud-service-key.json
```

install

```bash
helm upgrade -i kubecost cost-analyzer \
  --repo https://kubecost.github.io/cost-analyzer/ \
  --namespace kubecost --create-namespace \
  --version 2.6.1 \
  -f k8s/helm/values-kind.yaml
```

CLI

```bash
kubectl krew install cost
kubectl cost tui
kubectl cost node
kubectl cost namespace
kubectl cost deployment
```

## Grafana

Dashbaords: [11270](https://grafana.com/grafana/dashboards/11270-kubecost/)

## Kind

Add labels to worker nodes `kubectl edit nodes kind-worker`

```yaml
    failure-domain.beta.kubernetes.io/region: us-east-1
    failure-domain.beta.kubernetes.io/zone: us-east-1a  # change to b,c work nodes 2,3
    lifecycle: spot
    node.kubernetes.io/instance-type: c4.xlarge
    topology.kubernetes.io/region: us-east-1
    topology.kubernetes.io/zone: us-east-1a  # change to b,c work nodes 2,3
```

## REFERENCE

- [Docs](https://docs.kubecost.com/)
- [Tutorial](https://www.kubecost.com/kubernetes-tutorial)
- [Blog](https://blog.kubecost.com/)
- [Press](https://www.kubecost.com/press/)
- [Github](https://github.com/kubecost)
- [External Prometheus issue](https://github.com/kubecost/cost-analyzer-helm-chart/issues/2435)
  - [Solution](https://medium.com/@lordz.md/running-kubecost-with-custom-prometheus-in-aws-eks-e2f96b88b924)
- [Kubernetes Monitoring: A Complete Guide](https://www.kubecost.com/kubernetes-monitoring/)
