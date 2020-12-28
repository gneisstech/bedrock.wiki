# Configuration 
## Deployments
1. “BR_**Development**” 
1. “BR_**CI**” 

**File:** bedrock/configuration/deployments/br_deployments.yaml

| 'BR_Development' |                            |                            |                           |    
| ---------------- | -------------------------- | -------------------------- |-------------------------- |
|                  | **Keys**                   |                            | **Values**                | 
|                  | environment                |                            |                           |
|                  |                            | app: <br> name: <br> config: <br> | <br> 'dev' <br> './configuration/environments/br_k8s_dev.yaml'                                                           |
|                  | iaas                       |                            |                           |
|                  |                            | provider:                  | azure                     |
|                  | paas                       |                            |                           |
|                  | k8s                        |                            |                           |
|                  |                            | namespace: <br> context: <br>                          |
|                  | helm                       |                            |                           |
|                  |                            | migration_timeout: <br> umbrella: <br> storage: <br>   |
|  **'BR_CI'**     |                            |                            |                           |
|                  | **Keys**                   |                            | **Values**                | 
|                  | environment                |                            |                           |
|                  |                            | app: <br> name: <br> config: <br> | <br> 'ci' <br> './configuration/environments/br_k8s_ci.yaml'                                                           |
|                  | iaas                       |                            |                           |
|                  |                            | provider:                  | azure                     |
|                  | paas                       |                            |                           |
|                  | k8s                        |                            |                           |
|                  |                            | namespace: <br> context: <br>                          |
|                  | helm                       |                            |                           |
|                  |                            | migration_timeout: <br> umbrella: <br> storage: <br>   |



## Environments

**File:** bedrock/configuration/environments/br_k8s_dev.yaml

**File:** bedrock/configuration/environments/br_k8s_ci.yaml 

## Helm Charts

# Recipes
## Deploy BR_Development
1. Deploy Resource Groups

2. Deploy Networking
* Deploy public_ips 

* Deploy dns_zones 

* Deploy dns_a_records

* Deploy vnets 

3. Deploy Services
* Deploy KeyVaults
* Deploy Service Principals
* Deploy Container Registries
* Deploy Kubernetes Clusters 
* Deploy Storage Accounts
* Deploy Azure file shares
* Deploy Azure disk volumes
* Deploy Databases
* Deploy Server farms
* Deploy Virtual machines
* Deploy EventHub namespaces
* Deploy AuthN services
* Deploy Web services
* Deploy Application Gateways
 
4. Deploy 

## Deploy BR_CI
# Get started
## 1. Install Dependencies
**macOS:** 

1. brew install jq  
2. brew install yq (version 3.x) 
For yq-4.x: https://github.com/gneisstech/bedrock/issues/27  
3. brew install kubectl 
4. brew install azure-cli 
5. az login 
6. az account show –o json 

**Linux:** 

1. <> 
2. <> 
3. <> 
4. <> 
5. <> 
6. <> 

**Windows:** 

1. <> 
2. <> 
3. <> 
4. <> 
5. <> 
6. <> 

## 2. Clone Repository
git clone https://github.com/gneisstech/bedrock.git 

cd bedrock
 
## 3. Changes
Name your application, Configure Subscription & Tenant identifiers 

1. configuration/deployments/br_deployments.yaml

\- app: ``'br'``
\+ app: ``'<My App>'``

2. configuration/environments/br_k8s_dev.yaml 

\- app: ``'br'`` 
\+ app: ``'<My App>'`` -> Use the same name as above  

\- default_azure_subscription: &defaultAzureSubscription ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- tls_cert_subscription: &subscription_tls ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- dns_subscription: &subscription_dns ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\+ default_azure_subscription: &defaultAzureSubscription ``' '``  # subscription id 

\+ tls_cert_subscription: &subscription_tls ``' '``  # subscription id 

\+ dns_subscription: &subscription_dns ``' '``  # subscription id 

\- tenant: &brDefaultTenant ``'caadbe96-024e-4f67-82ec-fb28ff53d16d'``  # sponsored by Acuity Brands, Inc. 

\+ tenant: &brDefaultTenant ``' '``  # tenant id  

## 4. Create New Cluster
./recipes/deploy_environment_cluster.sh BR_Development 

## 5. Update Cluster
./recipes/deploy_environment_cluster.sh BR_Development 

## 6. Running Apps
1. **Sample Microservices Demo**

* Clone sample repository 
1. git clone https://github.com/GoogleCloudPlatform/microservices-demo.git  
1. cd microservices-demo 
* Deploy the sample app to the cluster 

kubectl apply -f ./release/kubernetes-manifests.yaml 

* Wait for the Pods to be ready 

kubectl get pods 

* Access the web frontend in a browser using the frontend’s EXTERNAL_IP, http://\<ip\> 

kubectl get service frontend-external | awk '{print $4}' 

EXTERNAL-IP 

\<ip\> 

* Undeploy the sample app

kubectl delete -f ./release/kubernetes-manifests.yaml 


## 7. Delete Cluster
./recipes/purge_environment_cluster.sh BR_Development 

\# retry a second time to remove cyclic dependencies in the resource group graph 

group delete --yes --name 

group delete --yes --name 

keyvault purge --name 

[[ note: by design, this does not necessarily purge keyvaults and other persistent data, depending on the metadata provided in the configuration files ]] 

# Roadmap
1. Backlog - https://github.com/gneisstech/bedrock/issues
