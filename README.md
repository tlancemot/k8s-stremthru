# Stremthru - Configuration Kubernetes

Ce dossier contient la configuration Kubernetes pour déployer Stremthru, un service de proxy/tunnel pour le streaming.

## Fichiers

- **`deployment.yaml`** - Définit le déploiement de l'application Stremthru
- **`service.yaml`** - Expose le déploiement en interne via un service ClusterIP
- **`configmap.yaml`** - Configure les variables d'environnement de l'application
- **`ingress.yaml`** - Expose l'application sur Internet avec TLS

## Prérequis

- Cluster Kubernetes fonctionnel
- Namespace `seedbox` créé
- Ingress controller Traefik installé
- Cert-manager configuré avec l'issuer `letsencrypt-prod` : Le certificat doit être valide pour que Stremio puisse valider l'utilisation de stremtrhu
- Votre serveur hébergeant K8S doit être accèssible depuis l'éxterieur (IP Fixe ou Dynamique avec Domaine ou Alias)

## Configuration

### Variables d'environnement (ConfigMap)

Avant le déploiement, modifiez le fichier `configmap.yaml` :

```yaml
STREMTHRU_PROXY_AUTH: "#### YOUR_PROXY_AUTH_HERE ####"  # Authentification du proxy
STREMTHRU_STORE_AUTH: "*:<provider>:<api_key>"          # Authentification du store
```

### Ingress

Avant le déploiement, modifiez le fichier `ingress.yaml` :

```yaml
tls:
  - hosts:
    - ### YOUR_DOMAIN_HERE ###  # Remplacez par votre url (stream.xxx.fr)
rules:
  - host: ### YOUR_DOMAIN_HERE ###  # Remplacez par votre url (stream.xxx.fr)
```

## Déploiement

```bash
# Créer le namespace si nécessaire
kubectl create namespace seedbox

# Appliquer toute la configuration
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml

# Ou en une seule commande
kubectl apply -f .
```

## Vérification

```bash
# Vérifier le déploiement
kubectl get pods -n seedbox

# Vérifier le service
kubectl get svc -n seedbox

# Vérifier l'ingress
kubectl get ingress -n seedbox

# Voir les logs
kubectl logs -n seedbox -l app=stremthru
```

## Ressources

- **Image Docker** : `muniftanjim/stremthru:latest`
- **Port** : 8080
- **Ressources CPU** : 100m (request) / 500m (limit)
- **Ressources Mémoire** : 128Mi (request) / 512Mi (limit)

## Mise à jour

Pour mettre à jour l'application :

```bash
# Redémarrer le déploiement
kubectl rollout restart deployment/stremthru -n seedbox

# Suivre le statut
kubectl rollout status deployment/stremthru -n seedbox
```

# Utilisation 
Une fois l'instance & l'ingress up : il suffit d'aller sur l'url de Stremtrhu, d'aller dans WARP et d'y indiquer l'url Torrention qu'on aurait utilisé en mode utilisateur unique.