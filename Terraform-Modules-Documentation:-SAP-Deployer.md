# Terraform Modules Documentation for SAP Deployer

This document provides an overview and documentation for the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_deployer/` directory. This module is designed to provision the infrastructure required for the SAP deployer, which is a critical component for managing and deploying SAP landscapes.

## SAP Deployer Module

### Path
[sap_deployer](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md)

### Description
The SAP Deployer module is responsible for setting up the infrastructure needed for the SAP deployer. This includes creating resource groups, setting up virtual machines, and configuring network settings. The deployer acts as a central point for managing the deployment of SAP landscapes, allowing for automation and simplification of the deployment process.

### Inputs
| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_Agent_IP"></a> [Agent\_IP](#input\_Agent\_IP) | If provided, contains the IP address of the agent | `any` | n/a | yes |
| <a name="input_additional_users_to_add_to_keyvault_policies"></a> [additional\_users\_to\_add\_to\_keyvault\_policies](#input\_additional\_users\_to\_add\_to\_keyvault\_policies) | List of object IDs to add to key vault policies | `any` | n/a | yes |
| <a name="input_agent_ado_url"></a> [agent\_ado\_url](#input\_agent\_ado\_url) | If provided, contains the Url to the ADO repository | `any` | n/a | yes |
| <a name="input_agent_pat"></a> [agent\_pat](#input\_agent\_pat) | If provided, contains the Personal Access Token to be used | `any` | n/a | yes |
| <a name="input_agent_pool"></a> [agent\_pool](#input\_agent\_pool) | If provided, contains the name of the agent pool to be used | `any` | n/a | yes |
| <a name="input_ansible_core_version"></a> [ansible\_core\_version](#input\_ansible\_core\_version) | If provided, the version of ansible core to be installed | `any` | n/a | yes |
| <a name="input_app_registration_app_id"></a> [app\_registration\_app\_id](#input\_app\_registration\_app\_id) | App registration app id | `any` | n/a | yes |
| <a name="input_app_service"></a> [app\_service](#input\_app\_service) | Details of the Application Service | `map` | `{}` | no |
| <a name="input_arm_client_id"></a> [arm\_client\_id](#input\_arm\_client\_id) | ARM client id | `any` | n/a | yes |
| <a name="input_assign_subscription_permissions"></a> [assign\_subscription\_permissions](#input\_assign\_subscription\_permissions) | Assign permissions on the subscription | `any` | n/a | yes |
| <a name="input_authentication"></a> [authentication](#input\_authentication) | Dictionary of authentication information | `any` | n/a | yes |
| <a name="input_auto_configure_deployer"></a> [auto\_configure\_deployer](#input\_auto\_configure\_deployer) | Value indicating if the deployer should be configured automatically | `any` | n/a | yes |
| <a name="input_bastion_deployment"></a> [bastion\_deployment](#input\_bastion\_deployment) | Value indicating if Azure Bastion should be deployed | `any` | n/a | yes |
| <a name="input_bastion_sku"></a> [bastion\_sku](#input\_bastion\_sku) | The SKU of the Bastion Host. Accepted values are Basic or Standard | `any` | n/a | yes |
| <a name="input_bootstrap"></a> [bootstrap](#input\_bootstrap) | Defines the phase of deployment | `any` | n/a | yes |
| <a name="input_configure"></a> [configure](#input\_configure) | Value indicating if deployer should be configured | `any` | n/a | yes |
| <a name="input_deployer"></a> [deployer](#input\_deployer) | Dictionary of information about the deployer | `any` | n/a | yes |
| <a name="input_deployer_vm_count"></a> [deployer\_vm\_count](#input\_deployer\_vm\_count) | Number of deployer VMs to create | `number` | `1` | no |
| <a name="input_dns_zone_names"></a> [dns\_zone\_names](#input\_dns\_zone\_names) | Private DNS zone names | `map(string)` | <pre>{<br>  "blob_dns_zone_name": "privatelink.blob.core.windows.net",<br>  "file_dns_zone_name": "privatelink.file.core.windows.net",<br>  "table_dns_zone_name": "privatelink.table.core.windows.net",<br>  "vault_dns_zone_name": "privatelink.vaultcore.azure.net"<br>}</pre> | no |
| <a name="input_enable_firewall_for_keyvaults_and_storage"></a> [enable\_firewall\_for\_keyvaults\_and\_storage](#input\_enable\_firewall\_for\_keyvaults\_and\_storage) | Boolean value indicating if firewall should be enabled for key vaults and storage | `bool` | `false` | no |
| <a name="input_enable_purge_control_for_keyvaults"></a> [enable\_purge\_control\_for\_keyvaults](#input\_enable\_purge\_control\_for\_keyvaults) | Disables the purge protection for Azure keyvaults. | `any` | n/a | yes |
| <a name="input_firewall_allowed_ipaddresses"></a> [firewall\_allowed\_ipaddresses](#input\_firewall\_allowed\_ipaddresses) | List of allowed IP addresses to be part of the firewall rule | `any` | n/a | yes |
| <a name="input_firewall_deployment"></a> [firewall\_deployment](#input\_firewall\_deployment) | Boolean flag indicating if an Azure Firewall should be deployed | `any` | n/a | yes |
| <a name="input_firewall_rule_subnets"></a> [firewall\_rule\_subnets](#input\_firewall\_rule\_subnets) | List of subnets that are part of the firewall rule | `any` | n/a | yes |
| <a name="input_infrastructure"></a> [infrastructure](#input\_infrastructure) | Dictionary of information about the common infrastructure | `any` | n/a | yes |
| <a name="input_key_vault"></a> [key\_vault](#input\_key\_vault) | The user brings existing Azure Key Vaults | `any` | n/a | yes |
| <a name="input_management_dns_resourcegroup_name"></a> [management\_dns\_resourcegroup\_name](#input\_management\_dns\_resourcegroup\_name) | String value giving the possibility to register custom dns a records in a separate resourcegroup | `string` | `null` | no |
| <a name="input_management_dns_subscription_id"></a> [management\_dns\_subscription\_id](#input\_management\_dns\_subscription\_id) | String value giving the possibility to register custom dns a records in a separate subscription | `string` | `null` | no |
| <a name="input_naming"></a> [naming](#input\_naming) | Defines the names for the resources | `any` | n/a | yes |
| <a name="input_options"></a> [options](#input\_options) | Dictionary of miscallaneous parameters | `any` | n/a | yes |
| <a name="input_place_delete_lock_on_resources"></a> [place\_delete\_lock\_on\_resources](#input\_place\_delete\_lock\_on\_resources) | If defined, a delete lock will be placed on the key resources | `any` | n/a | yes |
| <a name="input_public_network_access_enabled"></a> [public\_network\_access\_enabled](#input\_public\_network\_access\_enabled) | Defines if the public access should be enabled for keyvaults and storage accounts | `any` | n/a | yes |
| <a name="input_sa_connection_string"></a> [sa\_connection\_string](#input\_sa\_connection\_string) | Storage account connection string | `any` | n/a | yes |
| <a name="input_set_secret_expiry"></a> [set\_secret\_expiry](#input\_set\_secret\_expiry) | Set expiry date for secrets | `any` | n/a | yes |
| <a name="input_soft_delete_retention_days"></a> [soft\_delete\_retention\_days](#input\_soft\_delete\_retention\_days) | The number of days that items should be retained in the soft delete period | `any` | n/a | yes |
| <a name="input_spn_id"></a> [spn\_id](#input\_spn\_id) | SPN ID to be used for the deployment | `any` | n/a | yes |
| <a name="input_ssh-timeout"></a> [ssh-timeout](#input\_ssh-timeout) | SSH timeout | `any` | n/a | yes |
| <a name="input_subnets_to_add"></a> [subnets\_to\_add](#input\_subnets\_to\_add) | List of subnets to add to storage account and keyvaults firewall | `list` | `[]` | no |
| <a name="input_tf_version"></a> [tf\_version](#input\_tf\_version) | Terraform version to install on deployer | `any` | n/a | yes |
| <a name="input_use_custom_dns_a_registration"></a> [use\_custom\_dns\_a\_registration](#input\_use\_custom\_dns\_a\_registration) | Boolean value indicating if a custom dns a record should be created when using private endpoints | `bool` | `false` | no |
| <a name="input_use_private_endpoint"></a> [use\_private\_endpoint](#input\_use\_private\_endpoint) | Boolean value indicating if private endpoint should be used for the deployment | `any` | n/a | yes |
| <a name="input_use_service_endpoint"></a> [use\_service\_endpoint](#input\_use\_service\_endpoint) | Boolean value indicating if service endpoints should be used for the deployment | `any` | n/a | yes |
| <a name="input_use_webapp"></a> [use\_webapp](#input\_use\_webapp) | value indicating if webapp should be deployed | `bool` | `false` | no |
| <a name="input_webapp_client_secret"></a> [webapp\_client\_secret](#input\_webapp\_client\_secret) | App registration client secret | `any` | n/a | yes |


### Outputs
| Name | Description |
|------|-------------|
| <a name="output_created_resource_group_id"></a> [created\_resource\_group\_id](#output\_created\_resource\_group\_id) | Created resource group ID |
| <a name="output_created_resource_group_location"></a> [created\_resource\_group\_location](#output\_created\_resource\_group\_location) | Created resource group's location |
| <a name="output_created_resource_group_name"></a> [created\_resource\_group\_name](#output\_created\_resource\_group\_name) | Created resource group name |
| <a name="output_created_resource_group_subscription_id"></a> [created\_resource\_group\_subscription\_id](#output\_created\_resource\_group\_subscription\_id) | Created resource group' subscription ID |
| <a name="output_deployer_id"></a> [deployer\_id](#output\_deployer\_id) | Random ID for deployer |
| <a name="output_deployer_keyvault_user_arm_id"></a> [deployer\_keyvault\_user\_arm\_id](#output\_deployer\_keyvault\_user\_arm\_id) | Azure resource ID of the deployer key vault |
| <a name="output_deployer_private_ip_address"></a> [deployer\_private\_ip\_address](#output\_deployer\_private\_ip\_address) | Deployer private IP Addresses |
| <a name="output_deployer_public_ip_address"></a> [deployer\_public\_ip\_address](#output\_deployer\_public\_ip\_address) | Deployer Public IP Address |
| <a name="output_deployer_system_assigned_identity"></a> [deployer\_system\_assigned\_identity](#output\_deployer\_system\_assigned\_identity) | Deployer System Assigned Identity |
| <a name="output_deployer_uai"></a> [deployer\_uai](#output\_deployer\_uai) | Deployer User Assigned Identity |
| <a name="output_extension_ids"></a> [extension\_ids](#output\_extension\_ids) | Virtual machine extension id |
| <a name="output_firewall_id"></a> [firewall\_id](#output\_firewall\_id) | Firewall ID |
| <a name="output_firewall_ip"></a> [firewall\_ip](#output\_firewall\_ip) | Firewall private IP address |
| <a name="output_nsg_mgmt"></a> [nsg\_mgmt](#output\_nsg\_mgmt) | Management VNet NSG |
| <a name="output_pk_secret_name"></a> [pk\_secret\_name](#output\_pk\_secret\_name) | Public Key Secret Name |
| <a name="output_ppk_secret_name"></a> [ppk\_secret\_name](#output\_ppk\_secret\_name) | Private Key Secret Name |
| <a name="output_pwd_secret_name"></a> [pwd\_secret\_name](#output\_pwd\_secret\_name) | Password Secret Name |
| <a name="output_random_id"></a> [random\_id](#output\_random\_id) | Random ID for deployer |
| <a name="output_random_id_b64"></a> [random\_id\_b64](#output\_random\_id\_b64) | Random ID for deployer |
| <a name="output_subnet_bastion_address_prefixes"></a> [subnet\_bastion\_address\_prefixes](#output\_subnet\_bastion\_address\_prefixes) | Bastion Subnet Address Prefixes |
| <a name="output_subnet_mgmt_address_prefixes"></a> [subnet\_mgmt\_address\_prefixes](#output\_subnet\_mgmt\_address\_prefixes) | Management Subnet Address Prefixes |
| <a name="output_subnet_mgmt_id"></a> [subnet\_mgmt\_id](#output\_subnet\_mgmt\_id) | Management Subnet ID |
| <a name="output_subnet_webapp_id"></a> [subnet\_webapp\_id](#output\_subnet\_webapp\_id) | Webapp Subnet ID |
| <a name="output_user_vault_name"></a> [user\_vault\_name](#output\_user\_vault\_name) | Key Vault Name |
| <a name="output_username_secret_name"></a> [username\_secret\_name](#output\_username\_secret\_name) | Username Secret Name |
| <a name="output_vnet_mgmt_id"></a> [vnet\_mgmt\_id](#output\_vnet\_mgmt\_id) | Management VNet ID |
| <a name="output_webapp_id"></a> [webapp\_id](#output\_webapp\_id) | Webapp ID |
| <a name="output_webapp_identity"></a> [webapp\_identity](#output\_webapp\_identity) | Webapp Identity |
| <a name="output_webapp_url_base"></a> [webapp\_url\_base](#output\_webapp\_url\_base) | Webapp URL Base |

### Example Usage
```hcl
module "sap_deployer" {
  source = "../../terraform-units/modules/sap_deployer"
  additional_users_to_add_to_keyvault_policies = var.additional_users_to_add_to_keyvault_policies
  agent_ado_url = var.agent_ado_url
  Agent_IP = var.add_Agent_IP ? var.Agent_IP : ""
  agent_pat = var.agent_pat
  agent_pool = var.agent_pool
}
```

This module is a foundational piece for setting up SAP landscapes, providing the necessary infrastructure for the SAP deployer. For detailed usage and all configurable inputs, refer to the `.tf` files within the module directory.