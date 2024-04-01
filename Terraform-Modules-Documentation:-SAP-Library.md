# Terraform Modules Documentation for SAP Library

This document provides an overview and documentation for the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_library/` directory. This module is designed to provision the infrastructure required for the SAP library, which is a crucial component for storing SAP-related artifacts and configurations.

## SAP Library Module

### Path
[sap_library](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md)

### Description
The SAP Library module is responsible for setting up the infrastructure needed for the SAP library. This includes creating storage accounts, setting up access policies, and configuring network settings. The SAP library serves as a central repository for storing SAP-related artifacts, such as installation media, configuration templates, and Terraform state files. It facilitates the management and deployment of SAP landscapes by providing a centralized storage solution.

### Inputs
- [Agent_IP](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Optional IP address for the agent.
- [bootstrap](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Indicates whether to bootstrap the SAP library.
- [deployer](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Configuration for the deployer.
- [dns_label](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): The DNS label for the SAP library.
- [dns_zone_names](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): DNS zone names for the SAP library.
- [key_vault](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Configuration for the Key Vault.
- [naming](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Naming conventions for the resources.
- [storage_account_sapbits](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Configuration for the storage account used for SAP bits.
- [storage_account_tfstate](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): Configuration for the storage account used for Terraform state files.

### Outputs
- [created_resource_group_id](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): The ID of the created resource group.
- [created_resource_group_name](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/002_sap_library.md): The name of the created resource group.

### Example Usage
```hcl
module "sap_library" {
  source = "../../terraform-units/modules/sap_library"
  Agent_IP = var.add_Agent_IP ? var.Agent_IP : ""
  bootstrap = true
  dns_label = var.dns_label
  dns_zone_names = var.dns_zone_names
  key_vault = local.key_vault
  naming = local.custom_names
  storage_account_sapbits = local.storage_account_sapbits
  storage_account_tfstate = local.storage_account_tfstate
}
```

This module plays a vital role in the SAP landscape by providing a centralized storage solution for SAP-related artifacts. For detailed usage and all configurable inputs, refer to the `.tf` files within the module directory.