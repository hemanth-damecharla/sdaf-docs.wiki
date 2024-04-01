# Terraform Modules Documentation for SAP Landscape

This document provides an overview and documentation for the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_landscape/` directory. This module is designed to provision the infrastructure required for the SAP landscape, which is a key component in setting up and managing SAP environments on Azure.

## SAP Landscape Module

### Path
[sap_landscape](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#6%2C9-6%2C9)

### Description
The SAP Landscape module is tasked with setting up the infrastructure necessary for an SAP landscape. This encompasses creating and configuring network resources, setting up security groups, and provisioning storage accounts. The module aims to establish a robust and secure foundation for deploying SAP applications and databases, ensuring they operate within an optimized and controlled environment. The landscape setup is crucial for maintaining the integrity and performance of SAP systems, providing a scalable and flexible architecture that can support various SAP workloads.

### Inputs
- [additional_users_to_add_to_keyvault_policies](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#16%2C3-16%2C3): Specifies additional users to be added to the KeyVault policies.
- [Agent_IP](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#12%2C3-12%2C3): Optional IP address for the agent.
- [ANF_settings](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#18%2C3-18%2C3): Configuration for Azure NetApp Files.
- [authentication](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#19%2C3-19%2C3): Configuration for authentication.
- [create_transport_storage](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#20%2C3-20%2C3): Indicates whether to create transport storage.
- [deployer_tfstate](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#15%2C3-15%2C3): State file for the deployer.

### Outputs
- [diagnostics_storage_account](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_landscape/module.tf#22%2C3-22%2C3): The diagnostics storage account created or utilized by the module.
- [dns_zone_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#17%2C3-17%2C3): DNS zone names used or created by the module.
- [key_vault](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#19%2C3-19%2C3): The Key Vault created or utilized by the module.

### Example Usage
```hcl
module "sap_landscape" {
  source = "../../terraform-units/modules/sap_landscape"
  additional_users_to_add_to_keyvault_policies = var.additional_users_to_add_to_keyvault_policies
  Agent_IP = var.add_Agent_IP ? var.Agent_IP : ""
  ANF_settings = local.ANF_settings
  authentication = local.authentication
  create_transport_storage = var.create_transport_storage
}
```

This module is essential for creating a secure and efficient environment for SAP landscapes, providing the necessary infrastructure components and configurations. For detailed usage and all configurable inputs, refer to the `.tf` files within the module directory.