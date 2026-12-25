# TP6 – Monitoring du Cluster Kubernetes avec Prometheus et Grafana

**Réalisé par : Oumaima Mdaini**

## Présentation

Ce projet consiste à mettre en place une solution de monitoring d'un cluster Kubernetes à l'aide de **Prometheus** et **Grafana**.

L'objectif est de déployer une application de démonstration, collecter ses métriques, les visualiser dans des dashboards et observer la mise à jour de l'application avec Kubernetes.

## Technologies utilisées

- Kubernetes (Docker Desktop)
- kubectl
- Helm
- Prometheus
- Grafana
- Docker
- Git et GitHub

## Objectifs du TP

- Préparer et vérifier l'environnement Kubernetes.
- Installer Prometheus avec Helm.
- Explorer les métriques Kubernetes avec kube-state-metrics.
- Déployer l'application GoProm.
- Exposer et consulter les métriques de l'application.
- Configurer Prometheus pour collecter les métriques.
- Installer et configurer Grafana.
- Connecter Grafana à Prometheus.
- Créer un dashboard personnalisé.
- Importer un dashboard Kubernetes.
- Déployer une nouvelle version de l'application avec la stratégie Recreate.
- Nettoyer les ressources utilisées.

## Réalisation du TP

### 1. Préparation de l'environnement

Vérification du cluster Kubernetes et des outils nécessaires :

```bash
kubectl cluster-info
kubectl get nodes
helm version
```

### 2. Installation de Prometheus

Création du namespace et ajout du dépôt Helm :

```bash
kubectl create namespace monitoring

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update
```

Installation de Prometheus :

```bash
helm install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --version 31.0.2 \
  --set server.service.type=NodePort
```

### 3. Exploration de kube-state-metrics

Vérification des composants de monitoring installés dans le namespace `monitoring`.

### 4. Déploiement de l'application GoProm

Clonage du dépôt fourni dans l'énoncé :

```bash
git clone https://gitlab.com/devops_tps/k8s-deployment-strategies.git
```

Déploiement de la première version :

```bash
kubectl apply -f app-v1.yaml
```

L'application est déployée avec trois réplicas.

### 5. Observation de l'application et des métriques

L'application expose plusieurs endpoints :

| Port | Utilisation |
|---|---|
| 8080 | Interface principale |
| 8086 | Sondes de santé |
| 9101 | Métriques Prometheus |

Avec Docker Desktop, l'accès local a été réalisé par redirection de ports (`kubectl port-forward`).

### 6. Configuration de Prometheus

Les annotations suivantes permettent d'indiquer les informations de collecte des métriques :

```yaml
prometheus.io/scrape: "true"
prometheus.io/port: "9101"
```

L'interface Prometheus a été consultée localement.

### 7. Installation et configuration de Grafana

Création du secret d'authentification :

```bash
kubectl create secret generic grafana-auth -n monitoring --from-literal=admin-user=admin --from-literal=admin-password=admin
```

Ajout du dépôt et installation de Grafana :

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts

helm repo update

helm install grafana grafana-community/grafana \
  --namespace monitoring \
  --version 14.8.0 \
  --set admin.existingSecret=grafana-auth \
  --set service.type=NodePort \
  --set service.nodePort=32001
```

Connexion à Grafana et configuration de la source de données Prometheus avec l'URL :

```text
http://prometheus-server
```

### 8. Création du dashboard Grafana

Création d'un dashboard nommé **Monitoring Kubernetes** avec un panel de type Time series.

Requête PromQL utilisée :

```promql
sum(rate(http_requests_total{app="goprom"}[5m])) by (version)
```

Configuration de la légende :

```text
{{version}}
```

### 9. Importation d'un dashboard Kubernetes

Importation du dashboard Kubernetes depuis Grafana.com :

- Dashboard ID : `18283`
- Source de données : `prometheus`

### 10. Observation de la stratégie de déploiement

Déploiement de la deuxième version de l'application :

```bash
kubectl apply -f app-v2.yaml

kubectl rollout status deployment/goprom
```

La mise à jour a été effectuée avec succès selon la stratégie **Recreate**.

### 11. Nettoyage des ressources

Suppression des applications :

```bash
kubectl delete -f app-v1.yaml
kubectl delete -f app-v2.yaml
```

Désinstallation de Prometheus et Grafana :

```bash
helm uninstall prometheus -n monitoring
helm uninstall grafana -n monitoring
```

Suppression du namespace :

```bash
kubectl delete namespace monitoring
```

## Résultats obtenus

À la fin du TP :

- Prometheus a été installé et configuré pour collecter les métriques.
- L'application GoProm a été déployée avec trois réplicas.
- Les métriques HTTP ont été consultées et interrogées avec PromQL.
- Grafana a été connecté à Prometheus.
- Un dashboard personnalisé Monitoring Kubernetes a été créé.
- Un dashboard Kubernetes supplémentaire a été importé.
- La mise à jour vers la version 2 a été effectuée avec succès.
- Les ressources Kubernetes et les releases Helm ont été supprimées.

## Conclusion

Ce TP a permis de mettre en pratique le monitoring d'un cluster Kubernetes avec Prometheus et Grafana. Il a également permis de découvrir la collecte des métriques, leur visualisation et le suivi d'une mise à jour applicative avec Kubernetes.

## Dépôt source

Application GoProm et stratégies de déploiement utilisées :

https://gitlab.com/devops_tps/k8s-deployment-strategies.git

## Auteur

**Oumaima Mdaini**