## Configuration

### Deployments

- https://github.com/gneisstech/bedrock/blob/main/configuration/deployments/br_deployments.yaml

|**Deployment names**|                            |                            |                           |
|--------------------| -------------------------- | -------------------------- |-------------------------- |
|**1.'BR_Development'**|                            |                            |                           |    
|                  | **Keys**                   |                            | **Values**                | 
|                  | environment:               |                            |                           |
|                  |                            | app: <br> name: <br> config: <br> | <br> 'dev' <br> './configuration/environments/br_k8s_dev.yaml'                                                           |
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
|                  |                            | app: <br> name: <br> config: <br> | <br> 'ci' <br> './configuration/environments/br_k8s_ci.yaml'                                                           |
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

### Environments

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

## Recipes

Running https://github.com/gneisstech/bedrock/blob/main/recipes/deploy_environment_cluster.sh \<Deployment name\> 

1. Creates & Populates Configuration File **./.new_config** Per Input Deployment name **BR_Development | BR_CI**
2. Sets Environment Variables TARGET_CONFIG=**./.new_config** AZ_TRACE=az
3. Invokes Layers:
- Deploy IaaS - https://github.com/gneisstech/bedrock/blob/main/iaas/recipes/deploy_iaas.sh
  * Deploy **Resource Groups**
  * Deploy **Networking**
    * Deploy **public_ips**
    * Deploy **dns_zones**
    * Deploy **dns_a_records**
    * Deploy **vnets**

- Deploy PaaS - https://github.com/gneisstech/bedrock/blob/main/paas/recipes/deploy_paas.sh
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


