# AZ-001 - Azure Environment Setup

## Project Information

- Role: Azure Administrator
- Status: In Progress
- Date: 12/29/2026
- Difficulty: Beginner

## Business Scenario

Your infrastructure manager needs you to establish a development resource group while ensuring changes are made in the correct subscription.

## Objectives

- [x] Authenticate using Azure CLI
- [x] Retrieve subscription name, subscription ID, and tenant ID
- [x] Authenticate Using Azure PowerShell
- [x] Verify your active PowerShell context
- [x] Create rg-secure-lab using Azure CLI
- [x] Verify the resource group using PowerShell

## Technologies Used

- Microsoft Azure
- Azure CLI
- Azure PowerShell



## Implementation

### Step 1 - Authenticate using Azure CLI

I authenticated to Microsoft Azure using Azure CLI to establish an authenticated session. This allowed me to retrieve subscription information and mange Azure resources using my assigned permissions.

```PowerShell
az login
```

### Step 2 - Retrieve subscription name, subscription ID, and tenant ID

After successfully authenticating, I retrieved the active subscription name, subscription ID, and tenant ID. I reviewed this information to confirm that the Azure CLI session was targeting the intended subscription before deploying resources

```PowerShell
az account show
```

### Evidence
<img width="975" height="425" alt="image" src="https://github.com/user-attachments/assets/9b0b192e-915b-47b4-b408-81d4a2a4e5d2" />



### Step 3 - Authenticate Using Azure PowerShell

Authenticate my credentials using Azure PowerShell

```PowerShell
Connect-AzAccount
```

### Step 4 - Verify your active PowerShell context

I verified the active Azure PowerShell context to identify the authenticated account, subscription, tenant, and azure environment. This reduced the risk of deploying resources into an unintended subscription and incurring unexpected costs.

```PowerShell
Get-AzContext
```

### Evidence
<img width="975" height="170" alt="image" src="https://github.com/user-attachments/assets/69f22c45-71ae-43bb-b9f6-83193d5640b1" />


### Step 5 - Create rg-secure-lab using Azure CLI

I created a resource group named rg-secure-lab in the East US region to provide a logical container for development resources. This resource group will allow related resources to be managed collectively and provide a scope for applying access controls and governance policies.
```bash
az group create --name rg-secure-lab --location eastus
``` 

### Step 6 - Verify the resource group using PowerShell

```PowerShell
Get-AzResourceGroup
``` 

### Evidence
<img width="975" height="279" alt="image" src="https://github.com/user-attachments/assets/b97ab0bb-07cf-452c-9e37-911bf03cca15" />



## Validation

| Requirement | Expected Result | Actual Result | Status |
|---|---|---|---|
| Azure CLI authentication | Successful | Subscription information retrieved | Pass |
| PowerShell authentication | Successful | Active context retrieved | Pass |
| Active subscription name | Azure subscription 1 | Azure subscription 1 | Pass |
| Resource group name | rg-secure-lab | rg-secure-lab | Pass |
| Resource group location | eastus | eastus | Pass |
| Provisioning state | Succeeded | Succeeded | Pass |

### Validation Summary
All six validation checks passed. The resource group was successfully provisioned in the East US region and verified using Azure PowerShell



## Troubleshooting

No deployment errors were encountered during this lab.


## Security Considerations

* Verified the active subscription before deploying resources
* Reviewed the authenticated Azure PowerShell context
* Considered the operational impact of deploying resources into an unintended subscription 

## Cost Management

The resource group itself does not incur a direct charge. Resources deployed within the resource group may generate charges depending on their configuration and usage.


## Lessons Learned

* The importance of verifying subscription context
* The difference between Azure CLI and Azure PowerShell
* How resource groups organize Azure resources
* How a resource group location related to metadata storage
* Why resources can exist in different regions from their resource group

## Conclusion

Successfully established a development resource group named rg-secure-lab in the East US region using Azure CLI. I verified the active subscription context and confirmed successful resource group provisioning using Azure PowerShell. This lab strengthened my understanding of Azure resource management, subscription context, and the importance of validating infrastructure changes before proceeding with additional deployments.

