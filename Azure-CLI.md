## Resource Groups
az group show --name  "$(rg_name)"

group create --name "$(rg_name)" --location "$(rg_location)"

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

## 
