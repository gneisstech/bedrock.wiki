Application modernization around developing & deploying containerized applications on Kubernetes & “Infrastructure as Code”. This provides ways of provisioning infrastructure resources in the cloud, and a technology stack for applications through code and automation. This is an enablement to standardize and automate software delivery process, as well as improve collaboration across several teams.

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
- Google - https://github.com/GoogleContainerTools
  * [Go](https://github.com/google/go-containerregistry)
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