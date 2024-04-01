# Terraform Modules Documentation for SAP Deployer

This document provides an overview and documentation for the Terraform modules located in the `deploy/terraform/terraform-units/modules/sap_deployer/` directory. This module is designed to provision the infrastructure required for the SAP deployer, which is a critical component for managing and deploying SAP landscapes.

## SAP Deployer Module

### Path
[sap_deployer](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md)

### Description
The SAP Deployer module is responsible for setting up the infrastructure needed for the SAP deployer. This includes creating resource groups, setting up virtual machines, and configuring network settings. The deployer acts as a central point for managing the deployment of SAP landscapes, allowing for automation and simplification of the deployment process.

### Inputs
- [additional_users_to_add_to_keyvault_policies](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md): Specifies additional users to be added to the KeyVault policies.
- [agent_ado_url](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md): The Azure DevOps agent URL.
- [Agent_IP](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md): Optional IP address for the agent.
- [agent_pat](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md): The personal access token for the Azure DevOps agent.
- [agent_pool](https://github.com/hemanth-damecharla/sdaf-docs/blob/docs/Terraform-docs/001_sap_deployer.md): The Azure DevOps agent pool.

### Outputs
- No specific outputs are documented for this module.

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