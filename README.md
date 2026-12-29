# Homelab Kubernetes Platform (Proxmox + Terraform + kubeadm + Cilium)

Учебно-практическая платформа: 3 control-plane + 5 worker узлов Kubernetes v1.30
на Proxmox VE, развёрнутые через Terraform и настроенные под production-подходы.

## Стек
- Гипервизор Proxmox VE (nested virtualization)
- IaC Terraform (`bpg/proxmox`) — клонирование VM, cloud-init
- kubeadm + kube-vip (HA control plane, VIP)
- Cilium (CNI, kube-proxy replacement, Hubble)
- Ingress / L7: Cilium Ingress Controller + L2 announcements (без MetalLB)
- TLS: cert-manager
- Секреты: HashiCorp Vault (HA, auto-unseal) + External Secrets Operator
- Storage: local-path-provisioner (node-local PV)
- Мониторинг: kube-prometheus-stack (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics)
- Логи: Grafana Alloy → Loki → MinIO (S3, erasure coding) 
- Helm, GitOps (Argo CD), Prometheus/Grafana
- БД приложений: внешний PostgreSQL (вне кластера)
- UI кластера: Headlamp
- Приложения: vLLM, n8n, SearXNG, Open WebUI

## Архитектура
![Architecture](docs/architecture.png)
(или mermaid-блок)

## Что сделано
- 3 control-plane + 5 worker, etcd-кворум 3
- VIP 192.168.1.245 через kube-vip
- Cilium с kubeProxyReplacement=true
- Terraform-модуль для клонирования VM из шаблона
- Helm values для Cilium и приложений
Pod-адреса выдаются из плоского пула 10.0.100.0/24, host-network используют DaemonSet'ы Cilium, envoy, kube-vip и node-exporter. L2-анонсы: ноды разыгрывают ARP-ответственность за .240, при падении узла адрес переезжает на живой. Это failover входного адреса, а не балансировка между подами — распределение по бэкендам делает уже envoy.
<img width="833" height="235" alt="image" src="https://github.com/user-attachments/assets/563cdfdc-a90c-4a27-9e4f-64ffa684079c" />
Все три висят на одном IP 192.168.1.240 и раз различаются только заголовком Host — это shared-режим Cilium Ingress (ingressController.loadbalancerMode=shared, один сервис cilium-ingress в kube-system). TLS-секреты cert-manager'а Cilium синхронизирует в отдельный неймспейс cilium-secrets.
- Секреты: Vault + ESO
Vault развёрнут в HA на трёх подах (vault-0/1/2 на worker-1/2/3) с автоматическим unseal — ручной vault operator unseal после рестарта не нужен. External Secrets Operator забирает значения из Vault и материализует их в обычные Kubernetes Secret'ы.

## Проблемы и решения
- Медленный диск → ослабили liveness/readiness пробы
- kube-vip не получал Lease в k8s 1.29+ → super-admin.conf + ClusterRoleBinding
- registry.k8s.io недоступен → зеркало registry.aliyuncs.com + перетегирование

## Как повторить
# 1. Инфраструктура
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
# заполнить Proxmox API token / SSH-ключ
terraform init && terraform apply

# 2. Control plane (kube-vip static pod кладётся ДО init)
kubeadm init --control-plane-endpoint 192.168.1.245:6443 --upload-certs
kubeadm join 192.168.1.245:6443 --control-plane ...   # остальные CP
kubeadm join 192.168.1.245:6443 ...                   # воркеры

# 3. CNI
helm install cilium cilium/cilium -n kube-system -f kube-system/cilium/values.yaml

# 4. Базовые сервисы
kubectl apply -k local-path-storage/
kubectl apply -k cert-manager/

# 5. Секреты
kubectl apply -k vault/            # init, raft join, настройка auto-unseal
kubectl apply -k external-secrets/ # ClusterSecretStore + ExternalSecret

# 6. Наблюдаемость и приложения
kubectl apply -k monitoring/
kubectl apply -k observability/    # MinIO → Loki → Alloy
kubectl apply -k n8n/ -k ai-stack/
