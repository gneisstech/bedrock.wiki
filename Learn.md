Build on community learning from design & development to infrastructure & application modernization, leveraging open source, commodity utility technologies & investment made by the [Hyperscalers](https://leadingedgeforum.com/insights/constructing-cloud-native-business-capabilities-if-you-think-cloud-is-only-about-it-infrastructure-you-seriously-need-to-think-again/) in cloud-native applications and business capabilities.

# Architecture

## System

[Ackoff's Best: His Classic Writings on Management](https://www.amazon.com/gp/product/0471316342/)
  * [Russell L Ackoff From Mechanistic to Systemic thinking](https://www.youtube.com/watch?v=yGN5DBpW93g)
  * [Idealized Design, Systems Thinking, and a Model for OutlierInnovation, by Dr. Russell Ackoff](https://www.youtube.com/watch?v=spm2HUxgI30)
  * [If Russ Ackoff had given a TED Talk...](https://www.youtube.com/watch?v=OqEeIG8aPPk)
  * [Systems Thinking Speech by Dr. Russell Ackoff](https://www.youtube.com/watch?v=EbLh7rZ3rhU)

## Engineering

* [What in the World Is World-Class Engineering?](https://jdcarlston.medium.com/what-in-the-world-is-world-class-engineering-de966cdf7c0d)

### Models
* ["For understanding the specific proficiencies involved in creating a good Delivering to Optimizing agile team."](http://arlobelshee.github.io/AgileEngineeringFluency/?)
  * ["Staff Engineer"](https://staffeng.com/)
  * [Technical Leadership Masterclass](https://www.ruthmalan.com/Bredemeyer/Technical_Leadership_Masterclass_Overview.htm)
  * https://ti.to/bredemeyer/softwarearchitecturebundlespring2021/with/software-architecture-workshop-bundle-limited-early-enrollment 

"Whatever "experience" you think you need probably doesn't matter as much as that person's ability to learn whatever comes next. Invest in smart folks. The rest works out"

  * https://acloudguru.com/blog/business/why-you-should-invest-in-undervalued-people 

* “DORA 4” metrics are highly correlated with **business performance**. 1. deployment frequency, 2. lead time for changes, 3. time to restore service, and 4. change failure rate.
![FOUR KEYS](https://github.com/GoogleCloudPlatform/fourkeys/blob/main/images/dora-chart.png)
![FOUR KEYS](https://cdn.thenewstack.io/media/2019/08/3ffd3515-screen-shot-2019-08-22-at-7.43.52-am.png)

### DevOps

* [DORA-Research](https://www.devops-research.com/research.html) | [DORA-4 Keys](https://github.com/GoogleCloudPlatform/fourkeys)
  
**1. Diagrams and Documentation**
* https://structurizr.org/ - unique feature ... the decoupling of model authoring and diagram rendering.

**2. GitLab - A Cloud Native Architecture:**

* Overview - https://docs.gitlab.com/ee/README.html
* Security - https://about.gitlab.com/blog/2020/06/24/soc2-compliance/
* CI Pipelines - https://docs.gitlab.com/ee/ci/pipelines/pipeline_efficiency.html
* Infrastructure - https://docs.gitlab.com/ee/user/project/clusters/
* [DORA metrics In GitLab](https://about.gitlab.com/releases/2021/01/22/gitlab-13-8-released/)
  * https://gitlab.com/groups/gitlab-org/-/epics/4358

**3. TODO, Microsoft - GitHub, Azure, and VS(Studio & Code):**
* Overview - https://github.com/features 
  * Enterprise - https://github.com/enterprise#github-one
* [Development metrics In GitHub](https://github.com/enterprise#github-one)
  * https://github.com/features/insights

## Principles

Source: [Architecture Principles (draft)](https://ruthmalan.com/ByTopic/architecture/202102ArchitecturePrinciples.pdf)

Deliver working software frequently, from a couple of weeks to a couple of months, with a preference to the shorter timescale. 

Business people and developers must work together daily throughout the project. 

Build projects around motivated individuals. Give them the environment and support they need, and trust them to get the job done. 

The most efficient and effective method of conveying information to and within a development team is face-to-face conversation.

Working software is the primary measure of progress.

Agile processes promote sustainable development. The sponsors, developers, and users should be able to maintain a constant pace indefinitely.

Continuous attention to technical excellence and good design enhances agility.

Simplicity—the art of maximizing the amount of work not done—is essential.

The best architectures, requirements, and designs emerge from self-organizing teams.

At regular intervals, the team reflects on how to become more effective, then tunes and adjusts its behavior accordingly.

---

[Vijay Raghavendra](https://www.linkedin.com/in/vraghavendra/)

I had shared this a couple of folks previously. This is the framework we arrived at in my previous life after debating what characteristics were/were not important in the people on the team. Helped us with hiring and calibration during talent assessment, annual eval, etc. 

* **Get it Done**		
  * Prioritizes - Understand criticality of work and able to decide where and when to focus
  * Drives - Takes ownership. Ensures commitments are met
  * Runs fast and anticipates - Acts with a sense of urgency. Able to see around corners

* **Do it Right**
	
  * Adds Business Value - Understand business goals and ensures work adds right value
  * Delivers with Quality and Agility
	
* **Elevate**
		
  * Challenges and Influences
  * Builds Trust

* **Always Innovate**
		
  * Offers Vision - Articulates big picture 
  * Takes Risks

* **Lead**
		
  * Raises the bar
  * Develops talent in others
  * Innovates to accelerate

* **People Leadership**

  * Coaches and develops 
  * Attracts and Hires top talent

* **Inspires and Empowers**
	
  * Team Focused
  * Org Focused

## Open Source

* https://github.com/sponsors
* https://opencollective.com/
* https://twitter.com/ParisInBmore/status/1365472931757760512
* https://github.com/dirkriehle/coss-course
* https://monetize.substack.com/p/open-source-eras
* https://www.oss.fund/
* https://www.cognitect.com/blog/2020/12/15/sponsoring-open-source-developers

## API

[How to design a good API and why it matters](https://dl.acm.org/doi/10.1145/1176617.1176622)

https://cloud.google.com/blog/topics/developers-practitioners/database-cicd-database-spanner-liquibase

## Continuous Delivery

* [What is Continuous Delivery?](https://continuousdelivery.com/)

* https://stackoverflow.blog/2021/01/19/fulfilling-the-promise-of-ci-cd/

* [Semantic Versioning](https://semver.org/)
  * https://twitter.com/ahmetb/status/1362114431514071044

* Examples: microservices-demo
  * [Deployment](https://octopus.com/blog/ultimate-guide-to-k8s-microservice-deployments)
  * [Observability](https://github.com/lightstep/hipster-shop)

## Resilience

[Resilience engineering](https://github.com/lorin/resilience-engineering/blob/master/intro.md)

## Steering Changes - CRAWL, WALK & RUN

![APIs](https://github.com/ankumar/Architecture/blob/main/images/APIs.jpeg)

Source: [Mary Poppendieck on Six Decades of Software Engineering](https://www.meetup.com/DevOps-Lisbon/events/271172214/)

## Technology Platform

**Application modernization** - developing & deploying containerized applications on Kubernetes & “Infrastructure as Code”. This provides ways of provisioning infrastructure resources in the cloud, and a technology stack for applications through code and automation. This is an enablement to standardize and automate software delivery process, as well as improve collaboration across several teams.

- **Process** - Design & Decisions
  * **Writing** Request for Comments (RFCs) & Architecture Decision Records (ADRs) 
    * -> TODO

(TODO: Link to blog posts on medium Sharing stories of **Platform** & Applications development & deployment)

## Cloud

https://github.com/lynnlangit/learning-cloud

https://tanzu.vmware.com/developer/

### Azure

New eBook: Dapr for .NET Developers "Modern, distributed systems are in, and monolithic apps are out!" 
 
https://docs.microsoft.com/en-us/dotnet/architecture/dapr-for-net-developers/
1. State management 
2. Service invocation
3. Pub/sub
4. Bindings
5. Observability
6. Secrets
7. Dapr .NET SDK
 
* Sketchnote: https://cloud-skills.dev
* Article: https://aka.ms/visual-azure-acg
* Module: https://docs.microsoft.com/en-us/learn/modules/intro-to-azure-fundamentals/

## Containers

1. [Dockerfile](https://docs.docker.com/engine/reference/builder/)
2. .NET - https://devblogs.microsoft.com/dotnet/staying-safe-with-dotnet-containers/
3. [Open Repository for Container Tools](https://github.com/containers)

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


## Install Dependencies

## Deploy Sample Applications

### 1. Online Boutique - Sample cloud-native application with 10 microservices monorepo showcasing Kubernetes, Istio, gRPC & Observability 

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

# Azure

## Easy-way

```
az login
az account show
az account set --subscription <>
```   

```
docker pull gneisstech/bedrock_tools:latest 
docker run gneisstech/bedrock_tools:latest
```

```
TODO
```         

## Hard-way

### 1. Install Dependencies

- macOS: 

1. brew install jq  
2. brew install yq (version 3.x) 
workaround for yq-4.x: https://github.com/gneisstech/bedrock/issues/27  
3. brew install kubectl 
4. brew install azure-cli 
5. [Install Helm](https://helm.sh/docs/intro/install/)

### 2. Clone Repository

```
git clone https://github.com/gneisstech/bedrock.git 
cd bedrock
```
 
### 3. Configuration
 
```
az login
az account show
az account set --subscription <>
```

Edit configuration/environments/br_k8s_dev.yaml 

**1. Change Application Name**

\-  app: 'br'

\+  app: ``'<My App>'``

**2. Change Subscription to deploy resources**

\- default_azure_subscription: &defaultAzureSubscription ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- tls_cert_subscription: &subscription_tls ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- dns_subscription: &subscription_dns ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\+ default_azure_subscription: &defaultAzureSubscription ``'<My SubscriptionId>'``  # subscription id 

\+ tls_cert_subscription: &subscription_tls ``'<My SubscriptionId>'``  # subscription id 

\+ dns_subscription: &subscription_dns ``'<My SubscriptionId>'``  # subscription id 

**3. Change Tenant Identifier**

\- tenant: &brDefaultTenant ``'caadbe96-024e-4f67-82ec-fb28ff53d16d'``  # sponsored by Acuity Brands, Inc. 

\+ tenant: &brDefaultTenant ``'<My TenantId>'``  # tenant id  

**4. Change Application identifier**

\- bedrock_application_id: &bedrockApplicationID '24b765b5-8108-4374-8141-1a65c0fc42ab'  # Acuity Brands, Inc. sponsored demo application

\+ bedrock_application_id: &bedrockApplicationID ``'<My ApplicationId>'``  # My application

### 4. Create New Cluster

Linux/Mac (Bash):
```
$ ./recipes/deploy_environment_cluster.sh BR_Development 
```

### 5. Deployment

Linux/Mac (Bash):
```
az acr login -n <Registry Name> 
./recipes/deployment_helm_update.sh BR_Development
```

Access default application [docker-http-https-echo](https://br-dev.bedrock.gneiss-tech.net/br-echo), a Docker image that echoes request data as JSON

### 6. Update Cluster

Linux/Mac (Bash):
```
$ ./recipes/deploy_environment_cluster.sh BR_Development 
```

### 7. Delete Cluster

Linux/Mac (Bash):
```
$ ./recipes/purge_environment_cluster.sh BR_Development
``` 

[[ note: by design, this does not necessarily purge keyvaults and other persistent data, depending on the metadata provided in the configuration files ]] 

### Configuration

#### Deployments

- https://github.com/gneisstech/bedrock/blob/main/configuration/deployments/br_deployments.yaml

|**Deployment names**|                            |                            |                           |
|--------------------| -------------------------- | -------------------------- |-------------------------- |
|**1.'BR_Development'**|                            |                            |                           |    
|                  | **Keys**                   |                            | **Values**                | 
|                  | environment:               |                            |                           |
|                  |                            | app: <br> name: <br> config: <br> | <br> 'dev' <br> 'br_k8s_dev.yaml'                                                           |
|                  | iaas:                      |                            |                           |
|                  |                            | provider:                  | azure:                     |
|                  | paas:                      |                            |                           |
|                  | k8s:                       |                            |                           |
|                  |                            | namespace: <br> context: <br> pv_secret_namespace: <br>                         |
|                  | helm:                      |                            |                           |
|                  |                            | migration_timeout: <br> umbrella: <br> storage: <br>   |
|**2.'BR_CI'**     |                            |                            |                           |
|                  | **Keys**                   |                            | **Values**                | 
|                  | environment:               |                            |                           |
|                  |                            | app: <br> name: <br> config: <br> | <br> 'ci' <br> 'br_k8s_ci.yaml'                                                           |
|                  | iaas:                      |                            |                           |
|                  |                            | provider:                  | azure                     |
|                  | paas:                       |                            |                           |
|                  | k8s:                       |                            |                           |
|                  |                            | namespace: <br> context: <br> pv_secret_namespace: <br>                         |
|                  | helm:                      |                            |                           |
|                  |                            | migration_timeout: <br> umbrella: <br> storage: <br>   |
|**3.'BR_QA'**     |                            |                            |                           |
|                  | **Keys**                   |                            | **Values**                | 
|                  |                            |                            |                           |
|                  |                            |                            |                           |
|                  |                            |                            |                           |
|**4.'BR_Prod'**   |                            |                            |                           |
|                  | **Keys**                   |                            | **Values**                | 
|                  |                            |                            |                           |
|                  |                            |                            |                           |
|                  |                            |                            |                           |

#### Environments

- https://github.com/gneisstech/bedrock/blob/main/configuration/environments/br_k8s_dev.yaml
- https://github.com/gneisstech/bedrock/blob/main/configuration/environments/br_k8s_ci.yaml

| **Keys**                   |                            | **Values**                |    
| -------------------------- | -------------------------- |-------------------------- |
| app:                        |                            |                           |
| env:                        |                            | 'dev' or 'ci'             |
| metadata:                   |                            |                           |
|                             | default_azure_location: <br> default_azure_subscription: <br> tls_cert_subscription: <br> dns_subscription: <br> service_deployment: <br> app_registration: <br> k8s_namespace: <br> tags: <br> tls_secret_name:                            |                           |
| iaas:                       |                            |                           |
|                             | resource_groups: <br> <br> <br> <br> <br> <br> <br> networking: <br>           | Template: <br> 1.'Waf-##appenv##' <br> 2.'Data-##appenv##' <br> 3.'Kv-##appenv##' <br> 4.'Acr-##appenv##' <br> 5.'K8S-##appenv##' <br> 6.'AuditLog-Eh-##appenv##'       |
| paas:                       |                            |                           |
|                            | keyvaults: <br> service_principals: <br> databases: <br> container_registries: <br> storage: <br> event_hub_namespaces: <br> |     |
| k8s:                        |                            |                           |
|                             | clusters: <br> secrets: <br> datadog: <br>             |                           |
| saas:                       |                            |                           |
|                             | helm:                      |                           |

### Recipes

"Best practices should be operationalized as much as possible."

Running https://github.com/gneisstech/bedrock/blob/main/recipes/deploy_environment_cluster.sh \<Deployment name\> 

1. Creates & Populates Configuration File **./.new_config** Per Input Deployment name **BR_Development | BR_CI**
2. Sets Environment Variables TARGET_CONFIG=**./.new_config** AZ_TRACE=az
3. Invokes Layers:
- Deploy Azure IaaS - https://github.com/gneisstech/bedrock/blob/main/iaas/recipes/deploy_iaas.sh
  * Deploy **Resource Groups**
  * Deploy **Networking**
    * Deploy **public_ips**
    * Deploy **dns_zones**
    * Deploy **dns_a_records**
    * Deploy **vnets**

- Deploy Azure PaaS - https://github.com/gneisstech/bedrock/blob/main/paas/recipes/deploy_paas.sh
  * Deploy **KeyVaults**
  * Deploy **Service Principals**
  * Deploy **Container Registries**
  * Deploy **Kubernetes Clusters** 
  * Deploy **Storage Accounts**
  * Deploy **Azure file shares**
  * Deploy **Azure disk volumes**
  * Deploy **Azure blob stores**
  * Deploy **Databases**
  * Deploy **Server farms**
  * Deploy **Virtual machines**
  * Deploy **EventHub namespaces**

- Deploy SaaS - https://github.com/gneisstech/bedrock/blob/main/saas/recipes/deploy_saas.sh
  * Deploy AuthN services
  * Deploy Web services
  * Deploy Application Gateways
  * Apply Service Access Restrictions 
  * Register Application

4. Remove File **./.new_config**

# Containers

- [containers-from-scratch](https://github.com/lizrice/containers-from-scratch/blob/master/main.go)  

# Kubernetes Users Stories

- Zalando tech - https://github.com/zalando/public-presentations
- Tesla - 

# Kubernetes Failure Stories

- https://k8s.af/

# Kubernetes

- [Docs](https://kubernetes.io/docs/home/)
- [Kubernetes the Hard Way](https://acloudguru.com/course/kubernetes-the-hard-way)
- [K8s In 30 mins](https://github.com/r0hi7/k8s-In-30Mins)
- [Visual Way](https://gumroad.com/aurelievache)
- [learnk8s](https://learnk8s.io)
  * https://learnk8s.io/troubleshooting-deployments 
- [Getting started](https://kubernetes.io/docs/setup/)

## Tools 
1. CLI

- https://kubernetes.io/docs/reference/kubectl/

2. Web/Desktop
- Dashboard - https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/
- Headlamp - https://github.com/kinvolk/headlamp

3. iOS
- Kuber - https://apps.apple.com/us/app/kuber-kubernetes-dashboard/id1461666739

--- 
- Google 

"ko is an open-source tool developed at Google that helps you build container images from Go programs and push them to container registries ... ko does its job without requiring you to write a Dockerfile or even install Docker itself on your machine."

  * [ko](https://cloud.google.com/blog/topics/developers-practitioners/ship-your-go-applications-faster-cloud-run-ko)
  * https://github.com/GoogleContainerTools
- Azure
  * [.NET] - https://www.dotnetcurry.com/aspnet-core/kubernetes-for-developers
  * [.NET] - https://dev.to/mcklmt/build-and-deploy-net-5-app-with-github-actions-1de
- VMware - http://vmware.github.io/ https://carvel.dev/
- Lens - https://k8slens.dev/
- Kubevious - https://nethminiromina.medium.com/introducing-kubernetes-new-friend-kubevious-2b393f639d67

[10 Awesome K8s tools](https://docs.google.com/presentation/d/13k-Lhc-tVgUohrtKqAYIikaQCTsmuzzjhOe_hpwgUgw/edit#slide=id.g91ee8ae7fb_0_123)
1. k9s - https://k9scli.io/
2. Kubectl aliases - https://github.com/ahmetb/kubectl-aliases
3. Stern - https://github.com/wercker/stern
4. Dive - https://github.com/wagoodman/dive
5. Kubens - https://github.com/ahmetb/kubectx/blob/master/kubens
6. Kube-PS1 - https://github.com/jonmosco/kube-ps1
7. Kubectx - https://github.com/ahmetb/kubectx 
8. KubeSpy - https://github.com/pulumi/kubespy
9. Kube-Shell - https://github.com/cloudnativelabs/kube-shell
10. Kubectl - https://github.com/kubernetes/kubectl

## Deep Dive
  * https://github.com/shubheksha/kubernetes-internals 
  * https://www.usenix.org/conference/lisa19/presentation/petazzoni-talk
  * https://speakerdeck.com/thockin/

## Articles
  * https://blog.heptio.com/core-kubernetes-jazz-improv-over-orchestration-a7903ea92ca
  * https://www.mgasch.com/2021/01/listwatch-prologue/
  * https://www.mgasch.com/2018/08/k8sevents/