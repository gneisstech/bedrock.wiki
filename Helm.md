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

## Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).


## Bedrock Charts
- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO**

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

## Build Sample Charts

## Install Dependencies

- macOS: 

1. brew install jq
2. brew install yq (version 3.x) 
workaround for yq-4.x: https://github.com/gneisstech/bedrock/issues/27  
3. brew install kubectl 
4. brew install azure-cli 
5. [Install Helm](https://helm.sh/docs/intro/install/)

### Hello World

```
az login
```

```
mkdir -p $HOME/hello-world/helm
cd $HOME/hello-world/helm
```

```
helm create br-hello-world
```

Edit br-hello-world/Chart.yaml

```
version: 0.1.0-dev.private
appVersion: 'r0.1.0-dev.private'
```

Edit br-hello-world/values.yaml

```
repository: 'brdevregistry.azurecr.io/br-hello-world'
```

```
docker pull gcr.io/google-samples/node-hello:1.0 
```

```
docker tag gcr.io/google-samples/node-hello:1.0 brdevregistry.azurecr.io/br-hello-world:r0.1.0-dev.private
```

```
az acr login -n brdevregistry
```

```
docker push brdevregistry.azurecr.io/br-hello-world:r0.1.0-dev.private
```

```
helm package br-hello-world 
```

check & delete all versions of the previous chart if any 
``` 
az acr helm list -n brdevregistry -o table   
az acr helm delete -n brdevregistry br-hello-world 
```

```
az acr helm push -n brdevregistry.azurecr.io br-hello-world-0.1.0-dev.private.tgz
```

```
helm repo remove brdevregistry
az acr helm repo add -n brdevregistry
```

```
helm repo add brdevregistry https://brdevregistry.azurecr.io/helm/v1/repo
```

```
helm repo update
```

```
kubectl create namespace hello-world
```

```
helm install --namespace hello-world br-hello-world brdevregistry/br-hello-world --devel
```

```
kubectl --namespace hello-world get pods
kubectl --namespace hello-world port-forward <POD> 8080:80
```

```
http://127.0.0.1:8080 
```

```
helm del --namespace hello-world br-hello-world 
```

### microservices-demo

1. [Install Helm](https://helm.sh/docs/intro/install/)

2. Clone sample repositories 

Sample helm chart & recipes - **http-https-echo**

```
$ git clone https://github.com/gneisstech/http-https-echo.git
```

Sample cloud-native application with 10 microservices - **microservices-demo** 

```
$ git clone https://github.com/GoogleCloudPlatform/microservices-demo.git
$ cd microservices-demo
```

3. Versions are expected to follow Semantic Versioning (https://semver.org/)

```
$ touch semver.txt
```

4. Edit semver.txt & Update Version

5. Create new chart 

```
$ mkdir helm
$ cd helm
$ helm create br-<Service>
```

| Service                                              | Language      | Description                                                                                                                       |
| ---------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [frontend](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/frontend)                           | Go            | Exposes an HTTP server to serve the website. Does not require signup/login and generates session IDs for all users automatically. |
| [cartservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/cartservice)                     | C#            | Stores the items in the user's shopping cart in Redis and retrieves it.                                                           |
| [productcatalogservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/productcatalogservice) | Go            | Provides the list of products from a JSON file and ability to search products and get individual products.                        |
| [currencyservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/currencyservice)             | Node.js       | Converts one money amount to another currency. Uses real values fetched from European Central Bank. It's the highest QPS service. |
| [paymentservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/paymentservice)               | Node.js       | Charges the given credit card info (mock) with the given amount and returns a transaction ID.                                     |
| [shippingservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/shippingservice)             | Go            | Gives shipping cost estimates based on the shopping cart. Ships items to the given address (mock)                                 |
| [emailservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/emailservice)                   | Python        | Sends users an order confirmation email (mock).                                                                                   |
| [checkoutservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/checkoutservice)             | Go            | Retrieves user cart, prepares order and orchestrates the payment, shipping and the email notification.                            |
| [recommendationservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/recommendationservice) | Python        | Recommends other products based on what's given in the cart.                                                                      |
| [adservice](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/adservice)                         | Java          | Provides text ads based on given context words.                                                                                   |
| [loadgenerator](https://github.com/GoogleCloudPlatform/microservices-demo/tree/master/src/loadgenerator)                 | Python/Locust | Continuously sends requests imitating realistic user shopping flows to the frontend.                                              |


6. Edit br-adservice/values.yaml & Update repository to 'brdevregistry.azurecr.io/br-\<Service\>'

7. Build image

```
$ docker build . -f Dockerfile -t "brdevregistry.azurecr.io/br-<Service>:bedrock"
```

8. Copy recipes from sample repository http-https-echo

```
$ cd microservices-demo
$ cp -r ../http-https-echo/ci . 
```

9. Bless artifacts
```
$ ./ci/recipes/bless_development_artifacts.sh 
```

