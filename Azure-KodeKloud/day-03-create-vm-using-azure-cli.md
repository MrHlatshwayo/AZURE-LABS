# Day 3: Create VM using Azure CLI

- **Status:** Progress
- **Track:** 50 days of Azure

## Objectives
- What Azure concept or service was covered?
  This Labs tests my ability to provision and configure Virtual machine in Azure using the CLI
- What problem was this lab intended to solve?
The Nautilus DevOps team is in the process of migrating some of their workloads to Azure. One of the tasks involves creating a new Virtual Machine (VM) using the Azure CLI. The team does not have access to the Azure portal but can manage Azure resources via the `azure-client` host (the landing host for this lab).
## Azure Resources
Record resource groups, regions, subscriptions, and resources used here.
Requirememts:
1) Create a new Azure Virtual Machine named `nautilus-vm` using the Azure CLI in the existing resource group (find its name with `az group list --query "[].name" -o tsv`; creating new resource groups is not allowed).
2) Use the `Ubuntu2204` image and set the VM size to `Standard_B2s`.
3) Make sure the admin username is set to `azureuser` and SSH keys are generated for secure access.
4) Use `Standard_LRS` storage for the OS disk (`--storage-sku Standard_LRS`), disk size must be `30GB` and ensure the VM `nautilus-vm` is in the `running` state after creation.

`Note:` Run the commands in the lab terminal on the `azure-client` host. The Azure CLI there is already logged in (check with `az account show`); there are no portal credentials for this lab.

## Commands and Configuration
```bash
# Record Azure CLI commands and configuration used during the lab.
```

## Validation Evidence
Record screenshots, command output, portal checks, or other evidence here.

## Results
Record what was completed and any issues encountered.

## Notes
Record lessons learned, cleanup steps, and follow-up work.
