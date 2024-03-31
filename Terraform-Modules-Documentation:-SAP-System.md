# Terraform Modules Documentation: SAP System

This document provides an overview of the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_system/` directory. Each module is designed to provision specific components of an SAP system infrastructure in Azure. The documentation includes a brief description of each module, along with their inputs and outputs.

## Modules Overview

### 1. Common Infrastructure

- **Path**: [common_infrastructure](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/005_sap_system-004-common_infrastructure.md)
- **Description**: This module sets up the common infrastructure required for an SAP deployment, including networking components, security groups, and identity management.


### 2. AnyDB Node

- **Path**: [anydb_node](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/005_sap_system-002-anydb_node.md)
- **Description**: Provisions the infrastructure and VMs for hosting the AnyDB database used by SAP systems. Supports multiple database platforms.

### 3. Output Files

- **Path**: [output_files](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/005_sap_system-005-output_files.md)
- **Description**: Generates various output files such as inventory files, parameters files, and templates for further configuration or documentation purposes.

### 4. App Tier

- **Path**: [app_tier](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/005_sap_system-003-app_tier.md)
- **Description**: Manages the application tier of the SAP system, including the deployment of application servers, web dispatchers, and central services.

### 5. HDB Node

- **Path**: [hdb_node](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/005_sap_system-001-hdb_node.md)
- **Description**: Specifically designed for provisioning SAP HANA databases, this module handles the deployment of HANA DB VMs, including high availability configurations.

## Usage Example

To use these modules in your Terraform configuration, you would typically reference them in your module.tf file within the sap_system directory, specifying the source path and required inputs. For example:

```hcl
module "common_infrastructure" {
  source = "../../terraform-units/modules/sap_system/common_infrastructure"
  application_tier = local.application_tier
}
```

This documentation provides a high-level overview. For detailed usage and all configurable inputs and outputs, refer to the respective `.tf` files within each module directory.
