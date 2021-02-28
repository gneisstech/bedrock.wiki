# Bedrock Charts
- [umbrella](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/br-deployment-umbrella)

- [datadog](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/datadog)

- [neuvector](https://github.com/gneisstech/bedrock/tree/main/configuration/k8s/charts/neuvector-helm)

**TODO**

- [Redis](https://github.com/gneisstech/bedrock/issues/25)

- [Cassandra](https://github.com/gneisstech/bedrock/issues/6)

- [PostgreSQL](https://github.com/gneisstech/bedrock/issues/7)

- [Kafka](https://github.com/gneisstech/bedrock/issues/9)

- [Elastic](https://github.com/gneisstech/bedrock/issues/24)

- Time Series

# Registry

With [Helm 3](https://helm.sh/blog/helm-3-released/) the storage backend is [changing](https://helm.sh/blog/helm-3-preview-pt3/) to container registries. 

- [Artifact Hub](https://artifacthub.io/) is the official Helm charts repository.
- [Azure container registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) can be used as a host for Helm chart repositories.
- GitHub has added beta support for storing and managing public and private Helm Charts in the GitHub Container Registry to their roadmap for [Q2 2021](https://github.com/github/roadmap/projects/1).

Samples Charts:
  * https://gitlab.com/
    * https://gitlab.com/gitlab-org/charts/gitlab/-/blob/master/doc/architecture/architecture.md
    * https://charts.gitlab.io/ | https://docs.gitlab.com/charts/  
  * https://dagster.io/
    * https://github.com/dagster-io/dagster/tree/master/helm/dagster/templates
 
# Bedrock Cluster

```
docker pull gneisstech/bedrock_tools:latest 
```

```
az login
az account show
az account set --subscription <>
```   

## Deploy Sample Applications

### 1. Online Boutique - Sample cloud-native application with 10 microservices showcasing Kubernetes, Istio, gRPC & Observability 

* Clone sample repository (monorepo)

```
git clone https://github.com/GoogleCloudPlatform/microservices-demo.git  
cd microservices-demo 
```

* Sign in to Azure & set subscription

```
az login
az account set --subscription <My Subscription>
az account list -o table
```

* Kubernetes

```
az resource list -o table
az aks get-credentials --subscription <My Subscription> --resource-group <Kubernetes Resource Group> --name <Cluster> --overwrite-existing 
```

* Deploy the sample app to the cluster 

```
kubectl apply -f ./release/kubernetes-manifests.yaml --namespace demos 
```

TODO, HELM: https://github.com/GoogleCloudPlatform/microservices-demo/issues/447

* Wait for the Pods to be ready 

```
kubectl get pods 
```

* Access the web frontend in a browser using the frontend’s EXTERNAL_IP, http://\<ip\> 

```
kubectl get service frontend-external --namespace demos | awk '{print $4}' 
```

EXTERNAL-IP 

\<ip\>

* Undeploy the sample app

```
kubectl delete -f ./release/kubernetes-manifests.yaml --namespace demos
```

### 2. Backstage - Backstage is an open platform for building developer portals

```
git clone https://github.com/backstage/backstage.git
cd contrib/chart/backstage
```

Edit backstage-mydomain.yaml 

```
appConfig:
  app:
    baseUrl: https://backstage.mydomain.com
    title: Backstage
  backend:
    baseUrl: https://backstage.mydomain.com
    cors:
      origin: https://backstage.mydomain.com
  lighthouse:
    baseUrl: https://backstage.mydomain.com/lighthouse-api
  techdocs:
    storageUrl: https://backstage.mydomain.com/api/techdocs/static/docs
    requestUrl: https://backstage.mydomain.com/api/techdocs
```

```
helm dependency update
helm install -f backstage-mydomain.yaml --namespace demos --create-namespace backstage .
```

For Reference:

* [Backstage Developer Experience](https://backstage.io/demos)

* [Backstage Deployment](https://backstage.io/docs/getting-started/deployment-helm) 

## Build & Deploy Sample Charts

### 1. Hello World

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
helm install br-hello-world brdevregistry/br-hello-world --devel --namespace hello-world --create-namespace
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

### 2. microservices-demo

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