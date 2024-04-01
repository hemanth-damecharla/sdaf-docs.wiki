# Terraform Modules Documentation for SAP Name Generator

This document provides an overview and documentation for the Terraform module located in the `deploy/terraform/terraform-units/modules/sap_namegenerator/` directory. This module is designed to generate consistent and standardized names for resources within an SAP landscape deployed on Azure.

## SAP Name Generator Module

### Path
[sap_namegenerator](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#22%2C104-22%2C104)

### Description
The SAP Name Generator module plays a crucial role in the deployment of SAP landscapes by generating standardized names for various resources, including virtual machines, storage accounts, and network components. This ensures a consistent naming convention across the entire landscape, which simplifies management, enhances clarity, and supports automation processes. The module takes inputs such as environment details, location, and specific SAP identifiers to produce a comprehensive set of names that adhere to Azure naming restrictions and best practices.

### Inputs
- [codename](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#35%2C3-35%2C3): A unique code name for the deployment.
- [deployer_environment](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#36%2C3-36%2C3): The environment of the deployer.
- [deployer_location](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#37%2C3-37%2C3): The Azure region of the deployer.
- [environment](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#36%2C58-36%2C58): The deployment environment (e.g., dev, test, prod).
- [location](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#39%2C3-39%2C3): The Azure region for the deployment.
- [management_vnet_name](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#40%2C3-40%2C3): The name of the management virtual network.
- [random_id](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/run/sap_library/module.tf#41%2C3-41%2C3): A random ID to ensure uniqueness of certain resources.

### Outputs
- [keyvault_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#11%2C44-11%2C44): Names generated for Azure KeyVaults.
- [ppg_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#30%2C26-30%2C26): Names generated for Proximity Placement Groups.
- [prefix](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#31%2C26-31%2C26): Prefixes used for naming resources.
- [resource_prefixes](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#38%2C26-38%2C26): Prefixes for resource names.
- [resource_suffixes](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#39%2C26-39%2C26): Suffixes for resource names.
- [separator](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#41%2C26-41%2C26): The separator used in resource names.
- [storageaccount_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#43%2C26-43%2C26): Names generated for Azure Storage Accounts.
- [virtualmachine_names](file:///c%3A/Users/heman/Downloads/sap-automation/sap-automation-main/deploy/terraform/terraform-units/modules/sap_namegenerator/output.tf#57%2C26-57%2C26): Names generated for virtual machines.

### Example Usage
```hcl
module "sap_namegenerator" {
  source = "../../terraform-units/modules/sap_namegenerator"
  codename = "mydeployment"
  deployer_environment = "prod"
  deployer_location = "eastus"
  environment = "prod"
  location = "eastus"
  management_vnet_name = "vnet-mgmt"
  random_id = "123abc"
}
```

This module is integral to maintaining a clean and organized Azure environment for SAP landscapes, providing a systematic approach to naming resources. For detailed usage and all configurable inputs and outputs, refer to the `.tf` files within the module directory.