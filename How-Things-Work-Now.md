# Configuration 
## Deployments
## Environments
## Helm Charts 
# Recipes
## Deploy BR_Development 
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

## 4. Create New Cluster
./recipes/deploy_environment_cluster.sh BR_Development 

## 5. Update Cluster
./recipes/deploy_environment_cluster.sh BR_Development 

## 6. Running Apps

## 7. Delete Cluster
./recipes/purge_environment_cluster.sh BR_Development 

\# retry a second time to remove cyclic dependencies in the resource group graph 

group delete --yes --name 

group delete --yes --name 

keyvault purge --name 

[[ note: by design, this does not necessarily purge keyvaults and other persistent data, depending on the metadata provided in the configuration files ]] 

# Roadmap
1. Backlog - https://github.com/gneisstech/bedrock/issues
