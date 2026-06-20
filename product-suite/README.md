# Product Suite Helm Chart

This Helm chart deploys the entire product suite, which includes the Registry, Controller, Keycloak, and PostgreSQL.

The chart is designed to work out-of-the-box, with services pre-configured to connect to each other.

## Prerequisites

- Kubernetes cluster 1.19+
- Helm 3.2.0+

## Secrets Management

This chart requires the following secrets to be created manually in the cluster before deployment.

### Registry Secrets

The `registry` service requires a secret containing the application keys and JWT secrets. The default name for this secret is `registry-secret`.

You can create it with the following command:

```bash
kubectl create secret generic registry-secret \
  --from-literal=app-keys='<your-comma-separated-app-keys>' \
  --from-literal=admin-jwt-secret='<your-admin-jwt-secret>' \
  --from-literal=jwt-secret='<your-jwt-secret>' \
  --namespace your-namespace
```

## Installation

To install the chart with the release name `product-suite`:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm dependency update ./helm/product-suite
helm install product-suite ./helm/product-suite --namespace your-namespace
```

## Configuration

The top-level `values.yaml` is the main configuration file for the product suite. It is pre-configured to use the `keycloakx` chart for Keycloak and to share a single PostgreSQL instance between Keycloak and the Registry.

### Global PostgreSQL Settings

These settings are used to configure both the PostgreSQL subchart and the connection from the `registry` and `keycloak` services.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.postgresql.auth.database` | The name of the database to create. | `registry` |
| `global.postgresql.auth.username` | The username for the database. | `registry` |
| `global.postgresql.auth.password` | The password for the database user. If left blank, a random password will be generated. | `""` |
| `global.postgresql.auth.secretName`| The name of the secret that holds the PostgreSQL credentials. | `gaia-postgresql` |

### Service-Specific Settings

You can override the settings for each subchart (`registry`, `controller`, `keycloak`, `postgresql`) as needed. For example, to change the number of replicas for the registry:

```yaml
registry:
  replicaCount: 2
```

### Local Development

For local development (e.g., with Minikube or Docker Desktop), it's useful to expose services externally. A `values-dev.yaml` is provided for this purpose. It changes the `service.type` for `registry`, `controller`, and `keycloak` to `LoadBalancer`.

```bash
helm install gaia helm/product-suite --namespace gaia -f helm/product-suite/values-dev.yaml
```

After installation, you can get the external IP addresses for your services by running:

```bash
kubectl get services --namespace gaia
```
