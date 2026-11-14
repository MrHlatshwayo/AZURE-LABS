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
# First thing is to know details about my enviroment using the follwoing command:

azure-client ~ ➜  az account show
{
  "environmentName": "AzureCloud",
  "homeTenantId": "54c1a2d3-d100-453c-9636-3a109eb45552",
  "id": "f0c3bcdd-5ce2-4fa0-8cf3-41559747512b",
  "isDefault": true,
  "managedByTenants": [],
  "name": "Azure Free Labs",
  "state": "Enabled",
  "tenantId": "54c1a2d3-d100-453c-9636-3a109eb45552",
  "user": {
    "name": "6a5d6f3e-235f-48a5-aacf-2c32fa5c58ae",
    "type": "servicePrincipal"
  }
}

#Next step is finding out what the name of the resource group is using the command provided by the lab.
azure-client ~ ➜  az group list --query "[].name" -o tsv
kml_rg_main-2886f0df159e4c56

#Make sure to delete or clear any failed duplicates that could cause errors when trying to create a new resource.
azure-client ~ ➜  az vm delete -g <resource-group> -n nautilus-vm --yes
-bash: resource-group: No such file or directory

#Once we are certain we wont encounter issues, we can now create the VM according to the specifications of the lab.
azure-client ~ ✖ az vm create \                                       
  --resource-group kml_rg_main-2886f0df159e4c56 \
  --name nautilus-vm \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --storage-sku Standard_LRS \
  --os-disk-size-gb 30
SSH key files '/root/.ssh/id_rsa' and '/root/.ssh/id_rsa.pub' have been generated under ~/.ssh to allow SSH access to the VM. If using machines without permanent storage, back up your keys to a safe location.
{
  "fqdns": "",
  "id": "/subscriptions/f0c3bcdd-5ce2-4fa0-8cf3-41559747512b/resourceGroups/kml_rg_main-2886f0df159e4c56/providers/Microsoft.Compute/virtualMachines/nautilus-vm",
  "location": "eastus",
  "macAddress": "00-22-48-26-0C-12",
  "powerState": "VM running",
  "privateIpAddress": "10.0.0.4",
  "publicIpAddress": "20.106.248.8",
  "resourceGroup": "kml_rg_main-2886f0df159e4c56",
  "zones": ""
}
#Once the terminal confirms that the VM is created and running then we know the lab is complete.
```

## Validation Evidence
Record screenshots, command output, portal checks, or other evidence here.
![](Pasted%20image%2020261114161303.png)
## Results
Record what was completed and any issues encountered.
![](Pasted%20image%2020261114161343.png)
## Notes
Record lessons learned, cleanup steps, and follow-up work.
In this lab I learned the simplicity of using the CLI to provision resources. Some of the azure CLI syntax was unfamiliar to me so what I did as a best practice was to write down the steps i need to take on paper and from there I could now google the correct syntax to do what i need to do.