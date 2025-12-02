# Stremthru - Kubernetes Configuration

This folder contains the Kubernetes configuration to deploy Stremthru, a proxy/tunnel service for streaming.

## Files

- **`deployment.yaml`** - Defines the Stremthru application deployment
- **`service.yaml`** - Exposes the deployment internally via a ClusterIP service
- **`configmap.yaml`** - Configures the application's environment variables
- **`ingress.yaml`** - Exposes the application on the Internet with TLS

## Prerequisites

- Functional Kubernetes cluster
- `seedbox` namespace created
- Traefik ingress controller installed
- Cert-manager configured with the `letsencrypt-prod` issuer: The certificate must be valid for Stremio to validate the use of Stremthru
- Your server hosting K8S must be accessible from the outside (Fixed or Dynamic IP with Domain or Alias)

## Configuration

### Environment Variables (ConfigMap)

Before deployment, modify the `configmap.yaml` file:

```yaml
STREMTHRU_PROXY_AUTH: "#### YOUR_PROXY_AUTH_HERE ####"  # Proxy authentication
STREMTHRU_STORE_AUTH: "*:<provider>:<api_key>"          # Store authentication
```

### Ingress

Before deployment, modify the `ingress.yaml` file:

```yaml
tls:
  - hosts:
    - ### YOUR_DOMAIN_HERE ###  # Replace with your URL (stream.xxx.com)
rules:
  - host: ### YOUR_DOMAIN_HERE ###  # Replace with your URL (stream.xxx.com)
```

## Deployment

```bash
# Create the namespace if necessary
kubectl create namespace seedbox

# Apply all configuration
kubectl apply -f configmap.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml

# Or with a single command
kubectl apply -f .
```

## Verification

```bash
# Check the deployment
kubectl get pods -n seedbox

# Check the service
kubectl get svc -n seedbox

# Check the ingress
kubectl get ingress -n seedbox

# View the logs
kubectl logs -n seedbox -l app=stremthru
```

## Resources

- **Docker Image**: `muniftanjim/stremthru:latest`
- **Port**: 8080
- **CPU Resources**: 100m (request) / 500m (limit)
- **Memory Resources**: 128Mi (request) / 512Mi (limit)

## Update

To update the application:

```bash
# Restart the deployment
kubectl rollout restart deployment/stremthru -n seedbox

# Follow the status
kubectl rollout status deployment/stremthru -n seedbox
```

## Usage

Once the instance & ingress are up: simply go to the Stremthru URL, navigate to WARP and enter the Torrentio URL that you would have used in single-user mode.
