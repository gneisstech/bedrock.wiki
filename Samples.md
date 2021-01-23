## Install Dependencies

- macOS: 

1. brew install jq
2. brew install yq (version 3.x) 
workaround for yq-4.x: https://github.com/gneisstech/bedrock/issues/27  
3. brew install kubectl 
4. brew install azure-cli 
5. [Install Helm](https://helm.sh/docs/intro/install/)

## Deploy Sample Applications

### 1. Online Boutique - Sample cloud-native application with 10 microservices showcasing Kubernetes, Istio, gRPC

* Clone sample repository

```
git clone https://github.com/GoogleCloudPlatform/microservices-demo.git  
cd microservices-demo 
```

* Login to your cloud & set subscription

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

Edit backstage-mydomain.yaml 
appConfig:
  app:
    baseUrl: https://backstage.bedrock.gneiss-tech.net
    title: Backstage
  backend:
    baseUrl: https://backstage.bedrock.gneiss-tech.net
    cors:
      origin: https://backstage.bedrock.gneiss-tech.net
  lighthouse:
    baseUrl: https://backstage.bedrock.gneiss-tech.net/lighthouse-api
  techdocs:
    storageUrl: https://backstage.bedrock.gneiss-tech.net/api/techdocs/static/docs
    requestUrl: https://backstage.bedrock.gneiss-tech.net/api/techdocs

helm dependency update
helm install -f backstage-mydomain.yaml --namespace demos --create-namespace backstage .
```

For Reference https://backstage.io/docs/getting-started/deployment-helm 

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


