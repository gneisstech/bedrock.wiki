# Build & Deploy

## Containers

1. [Dockerfile](https://docs.docker.com/engine/reference/builder/)

## Pipelines

1. [Azure Pipelines](https://aka.ms/yaml):
  * Bedrock - https://github.com/gneisstech/bedrock/tree/bedrock-main/ci/pipelines/azure 
  * Service - https://github.com/gneisstech/http-https-echo/blob/master-bedrock/ci/pipelines/azure/bless_development_artifiacts.yml

2. [GitHub Pipelines](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
  * Bedrock - https://github.com/gneisstech/bedrock/issues/2
  * Actions - https://docs.github.com/en/actions/learn-github-actions/migrating-from-azure-pipelines-to-github-actions

## Helm

Helm is the package manager for Kubernetes and helps users define, manage, install, upgrade, and rollback even the most complex Kubernetes application. Helm uses a package format called [Charts](https://helm.sh/docs/topics/charts/) to describe a set of Kubernetes resources. The Helm Chart contains the resources described in the following table.
| Resource | Description |
|----------|-------------|
| Chart.yaml | Information about the chart. |
| values.yaml | Default configuration for the chart. |
| templates | Templates that combine with values to generate the Kubernetes manifest files. |
| --set, --values | additional values provided at deployment time which override values.yaml settings |

Refer to the guide on [Using Helm](https://helm.sh/docs/intro/using_helm/) for an explanation of useful Helm concepts.

The repo for the helm charts may look something like this:

```
$ tree -a charts/

charts/
└── My App
    ├── .helmignore
    ├── Chart.yaml
    ├── charts
    ├── templates
    │   ├── NOTES.txt
    │   ├── _helpers.tpl
    │   ├── deployment.yaml
    │   ├── ingress.yaml
    │   ├── service.yaml
    │   ├── serviceaccount.yaml
    │   └── tests
    │       └── test-connection.yaml
    └── values.yaml
```

See [helm repo](https://helm.sh/docs/helm/helm_repo/) for command documentation.

Best Practices:
- Official docs - https://helm.sh/docs/chart_best_practices/ 
- Codefresh - https://codefresh.io/docs/docs/new-helm/helm-best-practices/
- JFrog - https://jfrog.com/blog/helm-charts-best-practices/
- Bitnami - https://docs.bitnami.com/tutorials/series/best-practices-helm/

### Create Chart
```
$ helm create
```

See helm [create](https://helm.sh/docs/helm/helm_create/) for command documentation.

### Install Chart
```
$ helm install 
```

See helm [install](https://helm.sh/docs/helm/helm_install/) for command documentation.

### Dependencies
```
$ helm dependency
```

See helm [dependency](https://helm.sh/docs/helm/helm_dependency/) for command documentation.

### Uninstall Chart
```
$ helm uninstall
```

This removes all the Kubernetes components associated with the chart and deletes the release.

See helm [uninstall](https://helm.sh/docs/helm/helm_uninstall/) for command documentation.

### Upgrading Chart
```
$ helm upgrade --install
```

See helm [upgrade](https://helm.sh/docs/helm/helm_upgrade/) for command documentation.

# Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).

# Bedrock Charts
- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO**

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

# Edge

- Linux Foundation
  * https://stateoftheedge.com/
  * https://wiki.lfedge.org/display/LE/LF+Edge
  * https://github.com/lf-edge/edge-containers


