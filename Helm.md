Helm is the package manager for Kubernetes and helps users define, manage, install, upgrade, and rollback even the most complex Kubernetes application. Helm uses a package format called [Charts](https://helm.sh/docs/topics/charts/) to describe a set of Kubernetes resources. The Helm Chart contains the resources described in the following table.

| Resource | Description |
|----------|-------------|
| Chart.yaml | Information about the chart. |
| values.yaml | Default configuration for the chart. |
| templates | Templates that combine with values to generate the Kubernetes manifest files. |
| --set, --values | additional values provided at deployment time which override values.yaml settings |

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

### Create Chart

1. Clone sample repositories 

**http-https-echo** - Sample helm chart & recipes 

```
$ git clone https://github.com/gneisstech/http-https-echo.git
```

**microservices-demo** - Sample cloud-native application with 10 microservices showcasing Kubernetes, Istio, gRPC and OpenCensus.

```
$ git clone https://github.com/GoogleCloudPlatform/microservices-demo.git
```

2. Versions are expected to follow Semantic Versioning (https://semver.org/)

```
$ touch microservices-demo/semver.txt
```

3. Edit & Update Version microservices-demo/semver.txt

4. Create new chart 

```
$ mkdir -p microservices-demo/src/adservice/helm
$ cd microservices-demo/src/adservice
$ helm create adservice
```

5. Edit & Update description microservices-demo/adservice/Chart.yaml

6. Edit & Update repository microservices-demo/adservice/values.yaml

7. Copy recipes from sample repository http-https-echo

```
$ cp -r ../../../http-https-echo/ci . 
```

8. Build image

```
$ docker build . -f Dockerfile -t "br-adservice:bedrock" 
```

9. Bless

```
$ ./ci/recipes/bless_development_artifacts.sh 
```

See helm [create](https://helm.sh/docs/helm/helm_create/) for command documentation.

### Install Chart
```
$ helm install 
```

See helm [install](https://helm.sh/docs/helm/helm_install/) for command documentation.

### Dependencies
```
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

## Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).


## Charts
- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO**

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

## Best Practices

"Best practices should be operationalized as much as possible."

- Official docs - https://helm.sh/docs/chart_best_practices/ 
- Codefresh - https://codefresh.io/docs/docs/new-helm/helm-best-practices/
- JFrog - https://jfrog.com/blog/helm-charts-best-practices/
- Bitnami - https://docs.bitnami.com/tutorials/series/best-practices-helm/


