# Экспорт состояния кластера

Структура: `<namespace>/<app>/<kind>-<name>.yaml`, кластерные ресурсы — в `cluster/`.
Секреты: **пропущены (запусти с --with-secrets, если нужны)**

| Namespace | Приложение | Файлов |
|---|---|---|
| ai-stack | misc | 14 |
| ai-stack | openwebui | 1 |
| ai-stack | searxng | 1 |
| cert-manager | cainjector | 4 |
| cert-manager | cert-manager | 4 |
| cert-manager | misc | 1 |
| cert-manager | webhook | 6 |
| cilium-secrets | misc | 5 |
| default | misc | 3 |
| external-secrets | external-secrets | 5 |
| external-secrets | external-secrets-cert-controller | 3 |
| external-secrets | external-secrets-webhook | 4 |
| external-secrets | misc | 3 |
| kube-node-lease | misc | 1 |
| kube-public | misc | 6 |
| kube-system | cainjector | 2 |
| kube-system | cert-manager | 2 |
| kube-system | cilium-agent | 1 |
| kube-system | cilium-envoy | 2 |
| kube-system | cilium-operator | 1 |
| kube-system | headlamp | 4 |
| kube-system | hubble-peer | 1 |
| kube-system | kps | 1 |
| kube-system | kube-dns | 4 |
| kube-system | kubelet | 1 |
| kube-system | metrics-server | 5 |
| kube-system | misc | 69 |
| local-path-storage | local-path-provisioner | 1 |
| local-path-storage | misc | 6 |
| monitoring | grafana | 12 |
| monitoring | kps | 31 |
| monitoring | kube-prometheus-stack-prometheus | 1 |
| monitoring | kube-prometheus-stack-prometheus-operator | 5 |
| monitoring | kube-state-metrics | 5 |
| monitoring | misc | 6 |
| monitoring | prometheus | 3 |
| monitoring | prometheus-node-exporter | 4 |
| n8n | misc | 8 |
| n8n | n8n | 1 |
| observability | alloy | 5 |
| observability | loki | 5 |
| observability | minio | 11 |
| observability | misc | 4 |
| observability | promtail | 2 |
| vault | misc | 1 |
| vault | vault | 16 |

Всего объектов: 648 (пропущено транзиентных: 59)

Кластерные ресурсы в `cluster/`: 367 файлов

Применение через kustomize: `kubectl apply -k .` из корня либо подключай папки namespace к ArgoCD как Application по отдельности.