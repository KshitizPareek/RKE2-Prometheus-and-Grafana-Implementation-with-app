# RKE2 Cluster Installation & Monitoring Deployment

1 Master + 1 Worker | Helm | DAO 2048 | Prometheus & Grafana | NodePort

End-to-end runbook for a two-node RKE2 cluster. Commands are intended for a Linux system using systemd. Run cluster commands from the master unless stated otherwise.

# Topology and values to replace

- Master node: one Linux host; install the RKE2 server.

- Worker node: one Linux host; install the RKE2 agent.

- MASTER_IP: reachable private or public IP of the master (use the address the worker can route to).

- NODE_TOKEN: retrieve from the master; do not publish or place in shared documents.

- NodePort range is normally 30000–32767. Ensure chosen ports are unused and allowed by host/cloud firewalls.

# 1. Install RKE2 server on the master

On the master, install the RKE2 server using the official installation script:

```bash
curl -sfL https://get.rke2.io | sh -
```

Create the server configuration. Replace MASTER_IP with the address that agents and kubectl clients will use:

```bash
sudo mkdir -p /etc/rancher/rke2
sudo tee /etc/rancher/rke2/config.yaml >/dev/null <<'EOF'
node-name: master
write-kubeconfig-mode: "0644"
tls-san:
  - MASTER_IP
EOF
```

Enable and start the server:

```bash
sudo systemctl enable --now rke2-server
```

Watch startup:

```bash
sudo journalctl -u rke2-server -f
```

Retrieve the join token securely; copy it to the worker configuration:

```bash
sudo cat /var/lib/rancher/rke2/server/node-token
```

Configure kubectl on the master:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/rke2/rke2.yaml ~/.kube/config
sudo chown "$USER":"$USER" ~/.kube/config
export PATH="$PATH:/var/lib/rancher/rke2/bin"
echo 'export PATH="$PATH:/var/lib/rancher/rke2/bin"' >> ~/.bashrc
kubectl get nodes
```

**Note:** The kubeconfig's server address may be 127.0.0.1. For remote administration, securely copy it and replace the server address with https://MASTER_IP:6443; keep the certificate data intact.

# 2. Join the worker (RKE2 agent)

On the worker, install the RKE2 agent:

```bash
curl -sfL https://get.rke2.io | INSTALL_RKE2_TYPE=agent sh -
```

Create /etc/rancher/rke2/config.yaml. Use the full URL scheme and port 9345 for agent registration:

```bash
sudo mkdir -p /etc/rancher/rke2
sudo tee /etc/rancher/rke2/config.yaml >/dev/null <<'EOF'
server: https://MASTER_IP:9345
token: "NODE_TOKEN"
node-name: worker
EOF
```

Replace MASTER_IP and NODE_TOKEN with actual values. Start the agent:

```bash
sudo systemctl enable --now rke2-agent
sudo journalctl -u rke2-agent -f
```

Back on the master, confirm both nodes join:

```bash
kubectl get nodes -o wide
```

**Note:** The earlier agent error was caused by a server value written as IP:9345 without https://. Always use https://MASTER_IP:9345.

# 3. Install Helm on the master

Install Helm 3 using the official script:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

```bash
helm version
```

**Note:** If your environment is offline or restricts internet access, download the Helm release binary/package on a connected machine, transfer it to the master, and install it from the local archive.

# 4. Deploy DAO 2048 with Helm

```bash
helm repo add dao-2048 https://daocloud.github.io/dao-2048/
helm repo update
helm install my-dao-2048 dao-2048/dao-2048 --version 1.2.1 --namespace default
```

Check the release, pods, and Service:

```bash
helm status my-dao-2048 -n default
kubectl get pods,svc -n default -l app.kubernetes.io/instance=my-dao-2048
```

Identify the Service name and port. Do not rely on the Helm port-forward note for permanent access; use the NodePort step at the end.

# 5. Deploy Prometheus and Grafana using Helm

Install the kube-prometheus-stack chart (Prometheus Operator, Prometheus, Grafana, Alertmanager, exporters, and dashboards):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring
```

Wait for monitoring pods and inspect Services:

```bash
kubectl get pods -n monitoring
kubectl get svc -n monitoring
```

Expected key Service names in this deployment:

- monitoring-grafana (port 80)

- monitoring-kube-prometheus-prometheus (port 9090)

Get Grafana's generated admin password on the master (keep it private):

```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d
echo
```

Grafana username is typically admin. Change/rotate the password if it has been shared or exposed.

# 6. Expose applications with NodePort

NodePort makes the service accessible at NODE-IP:PORT on reachable cluster nodes. These commands patch the named Service and preserve its existing service/target port.

## 6.1 DAO 2048 — NodePort 32048

First discover the exact Service name:

```bash
kubectl get svc -n default -l app.kubernetes.io/instance=my-dao-2048
```

Set SERVICE_NAME to the name returned above. This JSON patch sets the Service type and adds nodePort to the first port entry:

```bash
kubectl patch svc SERVICE_NAME -n default --type='json' \
  -p='[
    {"op":"replace","path":"/spec/type","value":"NodePort"},
    {"op":"add","path":"/spec/ports/0/nodePort","value":32048}
  ]'
```

If /spec/type is not present or the service has multiple ports, inspect the YAML and use the correct existing port index:

```bash
kubectl get svc SERVICE_NAME -n default -o yaml
```

## 6.2 Grafana — NodePort 32000

```bash
kubectl patch svc monitoring-grafana -n monitoring --type='json' \
  -p='[
    {"op":"replace","path":"/spec/type","value":"NodePort"},
    {"op":"add","path":"/spec/ports/0/nodePort","value":32000}
  ]'
```

## 6.3 Prometheus — NodePort 32090

```bash
kubectl patch svc monitoring-kube-prometheus-prometheus -n monitoring --type='json' \
  -p='[
    {"op":"replace","path":"/spec/type","value":"NodePort"},
    {"op":"add","path":"/spec/ports/0/nodePort","value":32090}
  ]'
```

Verify all NodePorts:

```bash
kubectl get svc -n default
kubectl get svc -n monitoring
```

List node addresses:

```bash
kubectl get nodes -o wide
```

Use a reachable node IP (master or worker) in these URLs:

- DAO 2048: http://NODE_IP:32048

- Grafana: http://NODE_IP:32000

- Prometheus: http://NODE_IP:32090

# 7. Validation and troubleshooting

- **Nodes:** kubectl get nodes -o wide

- **System pods:** kubectl get pods -n kube-system

- **Application pods:** kubectl get pods -n default

- **Monitoring pods:** kubectl get pods -n monitoring

- **Services and NodePorts:** kubectl get svc -A

- **Service endpoints:** kubectl get endpoints SERVICE_NAME -n NAMESPACE

- **Agent logs:** sudo journalctl -u rke2-agent -n 100 --no-pager

- **Server logs:** sudo journalctl -u rke2-server -n 100 --no-pager

If a NodePort is unreachable, verify the Service has endpoints, confirm the selected node IP is routable, and allow the relevant TCP port in Linux/cloud firewall rules.

# Security and operational notes

- Do not expose Prometheus or Grafana directly to the public Internet without access controls. Restrict NodePorts to trusted networks or use an authenticated HTTPS ingress/reverse proxy.

- NodePort services are not automatically protected by authentication. Prometheus commonly has no login configured.

- For production monitoring, configure persistent storage and retention for Prometheus, and persistent storage/backup for Grafana as needed.

- Save RKE2 node tokens and Grafana credentials in a secure password manager; do not include secrets in this runbook.

- For production, pin chart versions and review chart values before upgrades.
