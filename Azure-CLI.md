## Resource Groups
az group show --name  "$(rg_name)"

group create --name "$(rg_name)" --location "$(rg_location)"

\# retry a second time to remove cyclic dependencies in the resource group graph 

group delete --yes --name 

group delete --yes --name 

## Network
az network public-ip show --name  "$(public_ip_name)" --resource-group "$(public_ip_resource_group)"

network public-ip create \
        --name "$(public_ip_name)" \
        --resource-group "$(ip_attr 'resource_group')" \
        --sku "$(ip_attr 'sku')" \
        --allocation-method "$(ip_attr 'allocation_method')" \
        --dns-name "$(public_ip_name)" \
        --version "$(ip_attr 'version')"

\# microsoft states "coming soon..."

\#        --zone "$(ip_attr 'zone')"

az network dns zone show \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"

network dns zone update \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"

dns zone create \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"


## 

keyvault purge --name 