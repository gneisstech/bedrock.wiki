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

| **Keys**                   |                            | **Values**                |    
| -------------------------- | -------------------------- |-------------------------- |
| app                        |                            |                           |
| env                        |                            | 'dev' or 'ci'             |
| metadata                   |                            |                           |
|                            | default_azure_location: <br> default_azure_subscription: <br> tls_cert_subscription: <br> dns_subscription: <br> k8s_namespace: <br> tags:                            |                           |
| iaas                       |                            |                           |
|                            | resource_groups:           | Template: 'Waf-##appenv##' <br> 'Data-##appenv##' <br> 'Kv-##appenv##' <br> 'Acr-##appenv##' <br> 'K8S-##appenv##' <br> 'AuditLog-Eh-##appenv##' |
| paas                       |                            |                           |
| k8s                        |                            |                           |
| saas                       |                            |                           |


