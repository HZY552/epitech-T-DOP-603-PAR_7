# Application de vote sur Kubernetes

Manifestes Kubernetes pour déployer l'[application de vote multi-services](https://github.com/HZY552/docker-voting-app) (page de vote, worker, page de résultats, Redis, PostgreSQL). Projet d'équipe Epitech (MSc Pro, module DevOps, juin 2024).

## Ressources déployées

| Fichiers | Contenu |
|---|---|
| `poll.*`, `result.*` | Deployments (2 réplicas), Services et Ingress (`poll.dop.io`, `result.dop.io`) |
| `worker.deployment.yaml` | Deployment du worker |
| `redis.*` | Deployment (Redis 5.0), Service, ConfigMap |
| `postgres.*` | Deployment (PostgreSQL 12), Service, ConfigMap, Secret, PersistentVolume et PersistentVolumeClaim de 5 Gi |
| `traefik.*` | Contrôleur d'Ingress Traefik 2.7 (2 réplicas) avec ServiceAccount, ClusterRole et ClusterRoleBinding |
| `cadvisor.daemonset.yaml` | DaemonSet cAdvisor pour les métriques des conteneurs |

## Déploiement

```bash
kubectl apply -f .
```

Les ressources sont créées dans les namespaces `default` (application), `kube-public` et `kube-system` (Traefik, cAdvisor). Les noms d'hôte `poll.dop.io` et `result.dop.io` sont à faire pointer vers l'entrée du cluster (fichier `hosts` en local).
