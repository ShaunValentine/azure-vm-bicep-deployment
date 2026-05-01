Azure Virtual Machine Deployment Using Bicep & GitHub Actions
This project deploys a fully parameterised Windows Server 2022 Virtual Machine into Azure using Bicep Infrastructure‑as‑Code and a GitHub Actions OIDC pipeline.

It demonstrates real‑world DevOps/SRE skills:

Modular IaC

Secure parameterisation

GitHub Actions CI/CD

Azure OIDC authentication

Automated VM provisioning

📁 Project Structure
Code
azure-vm-bicep-deployment/
│
├── main.bicep              # Parameterised Bicep template
├── parameters.json         # Deployment parameters
│
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions pipeline
🚀 Deployment Pipeline
The GitHub Actions workflow:

Authenticates to Azure using OIDC (no secrets)

Deploys the Bicep template to the target resource group

Applies all parameters from parameters.json

Trigger:
Any push to the main branch.

🧱 Infrastructure Deployed
Virtual Network

Subnet

Network Security Group

Public IP

Network Interface

Windows Server 2022 VM

🔧 How to Deploy Manually (Optional)
Code
az deployment group create \
  --resource-group cal-982-ab6 \
  --template-file main.bicep \
  --parameters parameters.json
📌 Learning Outcomes
This project demonstrates:

Azure IaC using Bicep

Secure parameterisation

GitHub Actions CI/CD

OIDC authentication

VM provisioning workflow

Professional repo structure

👤 Author
Shaun Valentine  
Cloud | DevOps | Platform Engineering
Woodbridge, UK