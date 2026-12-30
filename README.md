# Secure Azure VM Deployment with RBAC and Policy

Summary: a virtual machine in Azure secured with least-privilege
access, enforced tagging, disk encryption and cost monitoring.

## Overview
- **Goal:** Deploy a VM that follows governance and security baselines
- **Role:** Personal / lab project
- **Dates:** Nov 2026
- **Status:** Completed

## Architecture
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/1ad260d0-454e-4e7e-a4b9-3f93632315bd" />


## Services and Tools
Azure VMs, Entra ID, Azure RBAC, Azure Policy, Key Vault, Cost Management

## Implementation Steps
1. **Resource group and VM.** Created AzJohnnyMachado and deployed Standard B2ats v2 (2 vcpus, 1 GiB memory) running Linux in Canada Central (Zone 1).
2. **Identity.** Created the Entra ID user.
3. **Custom role.** Defined a role with only these actions: 
```
{    "properties": {        "roleName": "VM1 Operator (Least Privigele)",        "description": "Allows starting, stopping, restarting, and monitoring VM1 in AzJohnnyMachado without delete, RBAC, or Key Vault key access.",        "assignableScopes": [            "/subscriptions/a63f845b-a122-4a46-bffd-c5d2ccbb9126/resourceGroups/AzJohnnyMachado"        ],        "permissions": [            {                "actions": [                    "Microsoft.Resources/subscriptions/resourceGroups/read",                    "Microsoft.Network/bastionHosts/read",                    "Microsoft.Insights/Metrics/Read",                    "Microsoft.Insights/AlertRules/Read",                    "Microsoft.KeyVault/vaults/read"                ],                "notActions": [                    "Microsoft.Compute/diskEncryptionSets/delete",                    "Microsoft.Compute/virtualMachines/delete",                    "Microsoft.Compute/disks/delete",                    "Microsoft.Authorization/denyAssignments/write",                    "Microsoft.Authorization/diagnosticSettings/write",                    "Microsoft.Authorization/denyAssignments/delete",                    "Microsoft.Authorization/diagnosticSettings/delete",                    "Microsoft.Authorization/locks/write",                    "Microsoft.Authorization/locks/delete",                    "Microsoft.Authorization/policyAssignments/write",                    "Microsoft.Authorization/policyAssignments/delete",                    "Microsoft.Authorization/policyAssignments/privateLinkAssociations/write",                    "Microsoft.Authorization/policyAssignments/privateLinkAssociations/delete",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/write",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/delete",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/privateEndpointConnections/write",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/privateEndpointConnections/delete",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/privateEndpointConnectionProxies/write",                    "Microsoft.Authorization/policyAssignments/resourceManagementPrivateLinks/privateEndpointConnectionProxies/delete",                    "Microsoft.Authorization/policyDefinitions/write",                    "Microsoft.Authorization/policyDefinitions/delete",                    "Microsoft.Authorization/policyDefinitions/versions/write",                    "Microsoft.Authorization/policyDefinitions/versions/delete",                    "Microsoft.Authorization/policyEnrollments/delete",                    "Microsoft.Authorization/policyEnrollments/write",                    "Microsoft.Authorization/policyExemptions/delete",                    "Microsoft.Authorization/policyExemptions/write",                    "Microsoft.Authorization/policySetDefinitions/write",                    "Microsoft.Authorization/policySetDefinitions/delete",                    "Microsoft.Authorization/policySetDefinitions/versions/write",                    "Microsoft.Authorization/policySetDefinitions/versions/delete",                    "Microsoft.Authorization/roleAssignments/write",                    "Microsoft.Authorization/roleAssignments/delete",                    "Microsoft.Authorization/roleAssignmentScheduleRequests/write",                    "Microsoft.Authorization/roleAssignmentScheduleRequests/cancel/action",                    "Microsoft.Authorization/roleDefinitions/write",                    "Microsoft.Authorization/roleDefinitions/delete",                    "Microsoft.Authorization/roleEligibilityScheduleRequests/write",                    "Microsoft.Authorization/roleManagementPolicies/write",                    "Microsoft.Authorization/roleEligibilityScheduleRequests/whenApprovalRequired/write"                ],                "dataActions": [],                "notDataActions": [                    "Microsoft.KeyVault/vaults/keys/delete",                    "Microsoft.KeyVault/vaults/keys/purge/action"                ]            }        ]    }}
```
. Assigned it at VM scope, not the subscription.
4. **Policy.** Assigned "Require a tag and its value on resources" to the resource group to deny resources missing the tag "IT".
5. **Encryption.** Enabled disk encryption using SSE.
6. **Cost alert.** Set a budget with an alert at 80% of $100.

## Validation
| Test | Expected | Result |
|---|---|---|
| User starts/stops the VM | Allowed | [Pass] |
| User accesses other resources | Denied | [Pass] |
| Create an untagged resource | Blocked by policy | [Pass] |
| Disk encryption status | Encrypted | [Pass] |
| Budget alert | Email at threshold | [Pass] |

## Key Decisions
- **Custom role instead of built-in:** Built-in role granted more than needed.
- **Policy effect:** Blocks any create or update request that is missing required tag and returns a 403 Forbidden deployment failure. Because untagged resources cannot be deployed, the cost allocation in AzVMCostAlert stays accurate.
- **VM size and region:** Standard_B2s (Gen-2) in Canada Central — Canada Central (Toronto) minimizes network latency, ensures Canadian data residency and disk encryption. Standard_B2s keeps monthly compute spend well within the CA$100/month budget (AzVMCostAlert) while supporting Generation 2 security features.
