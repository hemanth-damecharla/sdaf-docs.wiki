# Terraform Modules Documentation for SAP Library

This document provides an overview and documentation for the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_library/` directory. This module is designed to provision the infrastructure required for the SAP library, which is a crucial component for storing SAP-related artifacts and configurations.

## SAP Library Module

### Path
[sap_library](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#5%2C9-5%2C9)

### Description
The SAP Library module is responsible for setting up the infrastructure needed for the SAP library. This includes creating storage accounts, setting up access policies, and configuring network settings. The SAP library serves as a central repository for storing SAP-related artifacts, such as installation media, configuration templates, and Terraform state files. It facilitates the management and deployment of SAP landscapes by providing a centralized storage solution.

### Inputs
- [Agent_IP](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#12%2C3-12%2C3): Optional IP address for the agent.
- [bootstrap](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#13%2C3-13%2C3): Indicates whether to bootstrap the SAP library.
- [deployer](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#9%2C48-9%2C48): Configuration for the deployer.
- [dns_label](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#16%2C3-16%2C3): The DNS label for the SAP library.
- [dns_zone_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#17%2C3-17%2C3): DNS zone names for the SAP library.
- [key_vault](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#19%2C3-19%2C3): Configuration for the Key Vault.
- [naming](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#22%2C3-22%2C3): Naming conventions for the resources.
- [storage_account_sapbits](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#26%2C3-26%2C3): Configuration for the storage account used for SAP bits.
- [storage_account_tfstate](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#27%2C3-27%2C3): Configuration for the storage account used for Terraform state files.

### Outputs
- [created_resource_group_id](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/output.tf#7%2C9-7%2C9): The ID of the created resource group.
- [created_resource_group_name](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/output.tf#12%2C9-12%2C9): The name of the created resource group.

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