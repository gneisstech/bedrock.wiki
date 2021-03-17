# Environments

DevOps - Like https://dev.to/jgoux/preview-environments-per-pull-request-using-aws-cdk-and-github-actions-bfi
Dev environments - Like https://www.gitpod.io/

# Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).
  * https://gitlab.com/gitlab-org/charts/gitlab/-/blob/master/doc/architecture/architecture.md
  * https://charts.gitlab.io/ | https://docs.gitlab.com/charts/  
 
## Charts

- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO:**

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

- Time Series DB




