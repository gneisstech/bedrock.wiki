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

az network dns record-set a show \
        --name "$(dns_a_record_host)" \
        --resource-group "$(dns_a_record_resource_group)" \
        --zone-name "$(dns_a_record_zone)" \
        --subscription "$(dns_a_record_subscription)"

network dns record-set a update \
        --name "$(dns_a_record_host)" \
        --resource-group "$(dns_a_record_resource_group)" \
        --zone-name "$(dns_a_record_zone)" \
        --subscription "$(dns_a_record_subscription)" \
        --target-resource "$(dns_target_resource)"

network dns record-set a create \
        --name "$(dns_a_record_host)" \
        --resource-group "$(dns_a_record_resource_group)" \
        --zone-name "$(dns_a_record_zone)" \
        --subscription "$(dns_a_record_subscription)" \
        --target-resource "$(dns_target_resource)" \
        --if-none-match \
        --ttl "$(dns_a_record_ttl)"

az network vnet show --name "$(vnet_name)" --resource-group "$(vnet_resource_group)"

network vnet create \
        --name "$(vnet_name)" \
        --resource-group "$(vnet_resource_group)" \
        --address-prefixes "$(vnet_cidr)"

network vnet subnet create \
        --name "$(subnet_name "${index}")" \
        --vnet-name "$(vnet_name)" \
        --resource-group "$(vnet_resource_group)" \
        --address-prefixes "$(subnet_cidr "${index}")"

## Services

az keyvault show --name "$(keyvault_name)" --resource-group "$(get_keyvault_rg)"

keyvault create \
        --name "$(keyvault_name)" \
        --resource-group "$(get_keyvault_rg)" \
        --enabled-for-template-deployment

keyvault set-policy \
            --name "$(keyvault_name)" \
            --spn "$(get_azure_pipeline_app_id)" \
            --secret-permissions get list set

keyvault purge --name 