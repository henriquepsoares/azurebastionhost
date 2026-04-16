# 🚀 Azure Networking & Secure Windows VM Deployment with Bastion

![Azure](https://img.shields.io/badge/Azure-Cloud-blue?logo=microsoftazure)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2019-blue?logo=windows)
![Networking](https://img.shields.io/badge/Networking-VNet%20%2F%20NSG-orange)
![Bastion](https://img.shields.io/badge/Azure%20Bastion-Secure%20Access-green)
![IaC](https://img.shields.io/badge/Infrastructure%20as%20Code-Azure%20CLI-purple)

---

## 💡 Overview

This project demonstrates a **secure and fully automated Azure infrastructure deployment** using **Azure CLI**, focusing on network architecture best practices.

The environment includes:
- 🌐 Virtual Network (VNet) with segmented subnets  
- 🔐 Network Security Groups (NSG) with custom rules  
- 🛡️ Azure Bastion for secure VM access (no public RDP exposure)  
- 🖥️ Windows Server 2019 virtual machine  
- 🔗 Network Interface (NIC) integration  
- ☁️ Public IP configuration for controlled access  

All resources are provisioned using **Infrastructure as Code (IaC)** principles.

---

## 🏗️ Architecture Components

- Resource Group
- Virtual Network (VNet)
- Default Subnet (VM workload)
- AzureBastionSubnet (secure access layer)
- Azure Bastion Host
- Network Security Group (NSG)
- NSG Rule (HTTP - Port 80)
- Public IPs (VM + Bastion)
- Network Interface (NIC)
- Windows Server 2019 VM

---

## ⚙️ Prerequisites

- Azure CLI installed
- Active Azure subscription
- Logged-in session:

```bash

az login

📦 Parameters Used
rg=rg-vmwin-bastion
location=brazilsouth
vm=vmwin
image=Win2019Datacenter
vnet=vnet-vm
ip=ipvm
ipbastion=ipbastion
sku=Standard_B2s
nic=nic-vm
nsg=nsg-vm
bastion=bastion-vm


📁 Step-by-Step Deployment

🔹 1. Create Resource Group

az group create -n $rg -l $location

🌐 2. Create Virtual Network (VNet)

az network vnet create \
  -n $vnet \
  -g $rg \
  --address-prefix 10.0.0.0/16 \
  --subnet-name default \
  --subnet-prefixes 10.0.0.0/24

🔒 3. Create Bastion Subnet

az network vnet subnet create \
  -n AzureBastionSubnet \
  -g $rg \
  --vnet-name $vnet \
  --address-prefix 10.0.1.0/26

🛡️ 4. Create Public IP for Bastion

az network public-ip create \
  -g $rg \
  -n $ipbastion \
  --sku Standard \
  -l $location

🛡️ 5. Deploy Azure Bastion Host

az network bastion create \
  -g $rg \
  -n $bastion \
  --public-ip-address $ipbastion \
  --vnet-name $vnet \
  -l $location
🔐 6. Create NSG (Network Security Group)

az network nsg create -g $rg -n $nsg -l $location

🌍 7. Allow HTTP (Port 80)

az network nsg rule create \
  -g $rg \
  --nsg-name $nsg \
  --name Allow-HTTP-All \
  --access Allow \
  --protocol Tcp \
  --direction Inbound \
  --priority 100 \
  --source-address-prefix Internet \
  --source-port-range "*" \
  --destination-address-prefix "*" \
  --destination-port-range 80

🔗 8. Associate NSG to Subnet

az network vnet subnet update \
  --vnet-name $vnet \
  -n default \
  -g $rg \
  --network-security-group $nsg

🌐 9. Create Public IP for VM

az network public-ip create -g $rg -n $ip --sku Standard -l $location
🔌 10. Create Network Interface (NIC)
az network nic create \
  -g $rg \
  -n $nic \
  --vnet-name $vnet \
  --subnet default \
  --network-security-group $nsg \
  --public-ip-address $ip

🖥️ 11. Deploy Windows Server VM

az vm create \
  -g $rg \
  -n $vm \
  --size $sku \
  --image $image \
  --nics $nic \
  --public-ip-sku Standard \
  --admin-username henrique \
  --admin-password Super1060$
🔐 Security Highlights

✔ No direct RDP exposure (Azure Bastion)
✔ Controlled inbound traffic via NSG
✔ Subnet segmentation (network isolation)
✔ Public IP only where required
✔ Cloud best practices applied

🎯 Final Result

After deployment, you will have:

🖥️ Windows Server VM running securely in Azure
🔐 Secure access via Azure Bastion (browser-based RDP)
🌐 Virtual network with proper segmentation
🛡️ Firewall rules controlled via NSG
☁️ Fully automated cloud infrastructure
🚀 Conclusion

This project demonstrates a real-world Azure network architecture using Infrastructure as Code (IaC) principles with Azure CLI.

It showcases:

Cloud networking design
Secure remote access (Bastion)
Automated provisioning
Production-style infrastructure patterns
⭐ If you like this project

Give it a ⭐ on GitHub and feel free to explore or improve the architecture!