## Resource Groups

```
az group show --name  "$(rg_name)"
group create --name "$(rg_name)" --location "$(rg_location)"
```

```
# retry a second time to remove cyclic dependencies in the resource group graph
group delete --yes --name 
group delete --yes --name
```

## Network

```
az network public-ip show --name  "$(public_ip_name)" --resource-group "$(public_ip_resource_group)"
network public-ip create \
        --name "$(public_ip_name)" \
        --resource-group "$(ip_attr 'resource_group')" \
        --sku "$(ip_attr 'sku')" \
        --allocation-method "$(ip_attr 'allocation_method')" \
        --dns-name "$(public_ip_name)" \
        --version "$(ip_attr 'version')"
# microsoft states "coming soon..."
#        --zone "$(ip_attr 'zone')"
```

```
az network dns zone show \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"
network dns zone update \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"
network dns zone create \
    --name "$(dns_zone_name)" \
    --resource-group "$(dns_zone_attr 'resource_group')" \
    --subscription "$(dns_zone_attr 'subscription')"
```

```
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
```

```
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
```

## Services

```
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
```

```
az acr show \
        --name "$(container_registry_name)" \
        --resource-group "$(container_registry_resource_group)"
acr create \
        --name "$(container_registry_name)" \
        --resource-group "$(container_registry_resource_group)" \
        --sku "$(acr_attr 'sku')" \
        --admin-enabled  "$(acr_attr 'admin_enabled')"
```

```
az storage account check-name \
        --name "$(jq -r -e '.name' <<< "${sa_name_json}" )" \
    | jq -r -e '.nameAvailable'
storage account update \
        --name "$(jq -r -e '.name' <<< "${sa_name_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${sa_name_json}" )" \
        --encryption-services "$(jq -r -e '.encryption_services' <<< "${sa_name_json}" )" \
        --https-only "$(jq -r -e '.https_only' <<< "${sa_name_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${sa_name_json}" )" \
        --tags $(jq -r -e '.tags' <<< "${sa_name_json}" )
storage account create \
        --name "$(jq -r -e '.name' <<< "${sa_name_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${sa_name_json}" )" \
        --location "$(jq -r -e '.location' <<< "${sa_name_json}" )" \
        --encryption-services "$(jq -r -e '.encryption_services' <<< "${sa_name_json}" )" \
        --https-only "$(jq -r -e '.https_only' <<< "${sa_name_json}" )" \
        --kind "$(jq -r -e '.kind' <<< "${sa_name_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${sa_name_json}" )" \
        --tags $(jq -r -e '.tags' <<< "${sa_name_json}" )
```

```
az storage share exists \
        --name "$(jq -r -e '.name' <<< "${fs_name_json}" )" \
        --connection-string "$(azure_storage_account_connection_string "${fs_name_json}" )" \
    | jq -r -e '.exists'
storage share update \
        --name "$(jq -r -e '.name' <<< "${fs_name_json}" )" \
        --connection-string "$(azure_storage_account_connection_string "${fs_name_json}" )" \
        --quota "$(jq -r -e '.quota' <<< "${fs_name_json}" )" \
        --account-name "$(jq -r -e '.storage_account_name' <<< "${fs_name_json}" )"
storage share create \
        --name "$(jq -r -e '.name' <<< "${fs_name_json}" )" \
        --connection-string "$(azure_storage_account_connection_string "${fs_name_json}" )" \
        --quota "$(jq -r -e '.quota' <<< "${fs_name_json}" )" \
        --account-name "$(jq -r -e '.storage_account_name' <<< "${fs_name_json}" )" \
        --metadata $(jq -r -e '.metadata' <<< "${fs_name_json}" )
```

```
az disk show \
        --name "$(jq -r -e '.name' <<< "${volume_name_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${volume_name_json}" )"
disk update \
        --name "$(jq -r -e '.name' <<< "${volume_name_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${volume_name_json}" )" \
        --size-gb "$(jq -r -e '.size_gb' <<< "${volume_name_json}" )" \
        --encryption-type "$(jq -r -e '.encryption_type' <<< "${volume_name_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${volume_name_json}" )"
disk create \
        --name "$(jq -r -e '.name' <<< "${volume_name_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${volume_name_json}" )" \
        --location "$(jq -r -e '.location' <<< "${volume_name_json}" )" \
        --os-type "$(jq -r -e '.os_type' <<< "${volume_name_json}" )" \
        --size-gb "$(jq -r -e '.size_gb' <<< "${volume_name_json}" )" \
        --encryption-type "$(jq -r -e '.encryption_type' <<< "${volume_name_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${volume_name_json}" )" \
        --tags "$(jq -r -e '.tags' <<< "${volume_name_json}" )" \
        $(disk_volume_zone_option_if_present "${volume_name_json}" 'zone' 'zone')
```

```
az sql server show \
        --name "$(database_server_name)" \
        --resource-group "$(database_server_resource_group)"
sql server create \
        --name "$(database_server_name)" \
        --resource-group "$(database_server_resource_group)" \
        --assign-identity \
        --admin-user "$(database_server_admin_name)" \
        --admin-password "$(database_server_admin_password)"
sql server firewall-rule create \
        --server "$(database_server_name)" \
        --resource-group "$(database_server_resource_group)" \
        --name "$(server_attr 'default_firewall_rule.name')" \
        --start-ip-address "$(server_attr 'default_firewall_rule.start_ip_address')" \
        --end-ip-address  "$(server_attr 'default_firewall_rule.end_ip_address')"
```

```
az vm show \
        --name "$(virtual_machine_name)" \
        --resource-group "$(virtual_machine_resource_group)"
vm create \
        --name "$(virtual_machine_name)" \
        --resource-group "$(virtual_machine_resource_group)" \
        --assign-identity \
        --admin-user "$(virtual_machine_admin_name)" \
        --admin-password "$(virtual_machine_admin_password)" \
        --license-type "$(server_attr 'license_type')" \
        --public-ip-address "$(server_attr 'public_ip_address')" \
        --os-disk-caching "$(server_attr 'disks.os_disk.os_disk_caching')" \
        --os-disk-name "$(server_attr 'disks.os_disk.os_disk_name')" \
        --os-disk-size-gb "$(server_attr 'disks.os_disk.os_disk_size_gb')" \
        --location "$(server_attr 'location')" \
        --image "$(server_attr 'image')" \
        --size "$(server_attr 'size')" \
        --priority "$(server_attr 'priority')" \
        --authentication-type  "$(server_attr 'authentication_type')" \
        --vnet-name "$(server_attr 'vnet_name')" \
        --subnet "$(server_attr 'subnet_name')" \
        --data-disk-caching "$(server_attr 'disks.data_disks.data_disk_caching')" \
        --data-disk-sizes-gb "$(data_disk_sizes_gb)"
```

```
eventhubs namespace update \
        --name "$(jq -r -e '.name' <<< "${namespace_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${namespace_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${namespace_json}" )" \
        --capacity "$(jq -r -e '.capacity' <<< "${namespace_json}" )" \
        --enable-auto-inflate "$(jq -r -e '.auto_inflate' <<< "${namespace_json}" )" \
        --enable-kafka "$(jq -r -e '.enable_kafka' <<< "${namespace_json}" )" \
        --maximum-throughput-units "$(jq -r -e '.maximum_throughput_units' <<< "${namespace_json}" )" \
        --default-action "$(jq -r -e '.network_rules_default_action' <<< "${namespace_json}" )" \
        --tags $(jq -r -e '.tags' <<< "${namespace_json}" )
eventhubs namespace create \
        --name "$(jq -r -e '.name' <<< "${namespace_json}" )" \
        --resource-group "$(jq -r -e '.resource_group' <<< "${namespace_json}" )" \
        --location "$(jq -r -e '.location' <<< "${namespace_json}" )" \
        --sku "$(jq -r -e '.sku' <<< "${namespace_json}" )" \
        --capacity "$(jq -r -e '.capacity' <<< "${namespace_json}" )" \
        --enable-auto-inflate "$(jq -r -e '.auto_inflate' <<< "${namespace_json}" )" \
        --enable-kafka "$(jq -r -e '.enable_kafka' <<< "${namespace_json}" )" \
        --maximum-throughput-units "$(jq -r -e '.maximum_throughput_units' <<< "${namespace_json}" )" \
        --default-action "$(jq -r -e '.network_rules_default_action' <<< "${namespace_json}" )" \
        --tags $(jq -r -e '.tags' <<< "${namespace_json}" )
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```

```
```






