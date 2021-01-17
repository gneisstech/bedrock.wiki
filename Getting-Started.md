## 1. Install Dependencies

- macOS: 

1. brew install jq  
2. brew install yq (version 3.x) 
workaround for yq-4.x: https://github.com/gneisstech/bedrock/issues/27  
3. brew install kubectl 
4. brew install azure-cli 
5. az login 

- Linux: 

1. <> 
2. <> 
3. <> 
4. <> 
5. <> 
6. <> 

- Windows: 

1. <> 
2. <> 
3. <> 
4. <> 
5. <> 
6. <> 

## 2. Clone Repository

```
$ git clone https://github.com/gneisstech/bedrock.git 
$ cd bedrock
```
 
## 3. Configuration
**1. Name your application**

1. Edit configuration/deployments/br_deployments.yaml

\- app: ``'br'``
\+ app: ``'<My App>'``

2. Edit configuration/environments/br_k8s_dev.yaml 

\- app: ``'br'`` 
\+ app: ``'<My App>'`` -> Use the same name as above  

**2. Change Subscription identifier**

Edit configuration/environments/br_k8s_dev.yaml 

\- default_azure_subscription: &defaultAzureSubscription ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- tls_cert_subscription: &subscription_tls ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\- dns_subscription: &subscription_dns ``'c5f809dc-aa76-428e-a859-9e54a5510fb7'``  # Acuity Brands, Inc. Bedrock-Dev 

\+ default_azure_subscription: &defaultAzureSubscription ``'<My SubscriptionId>'``  # subscription id 

\+ tls_cert_subscription: &subscription_tls ``'<My SubscriptionId>'``  # subscription id 

\+ dns_subscription: &subscription_dns ``'<My SubscriptionId>'``  # subscription id 

**3. Change Tenant identifier**

Edit configuration/environments/br_k8s_dev.yaml 

\- tenant: &brDefaultTenant ``'caadbe96-024e-4f67-82ec-fb28ff53d16d'``  # sponsored by Acuity Brands, Inc. 

\+ tenant: &brDefaultTenant ``'<My TenantId>'``  # tenant id  

## 4. Create New Cluster

Linux/Mac (Bash):
```
$ ./recipes/deploy_environment_cluster.sh BR_Development 
```

## 5. Update Cluster

Linux/Mac (Bash):
```
$ ./recipes/deploy_environment_cluster.sh BR_Development 
```

## 6. Delete Cluster

Linux/Mac (Bash):
```
$ ./recipes/purge_environment_cluster.sh BR_Development
``` 

[[ note: by design, this does not necessarily purge keyvaults and other persistent data, depending on the metadata provided in the configuration files ]] 
