# Core-AzureAdmin-lab
Azure Core Administration Lab (AZ-104 Project)

A complete, hands-on Azure Administrator project covering identity, governance, networking, compute, storage, monitoring, and backup — aligned with all 5 domains of the AZ-104 exam.


## 📌 Project Overview
This project simulates a small company’s Azure environment and demonstrates the skills required of a Junior Azure Administrator.

All resources were deployed and configured using the Azure free tier.

You will see:
  Azure AD identity management
  RBAC permissions & least privilege
  Virtual networks & NSGs
  A production-style VM deployment
  Storage account with secured access
  Monitoring dashboards + alert rules
  Backup & restore demonstration
  Azure Policy compliance controls


This project proves familiarity with the core day-to-day responsibilities of an Azure Admin.




## Azure Services Used
  
  Azure Active Directory (Users, Groups, Sign-in Logs)
  
  Role-Based Access Control (RBAC)
  
  Azure Policy
  
  Resource Groups
  
  Virtual Networks & Subnets
  
  Network Security Groups
  
  Virtual Machines
  
  Azure Storage Accounts
  
  Azure Monitor (Metrics, Alerts, Dashboards)
  
  Azure Backup
  
  Log Analytics Workspace




## Step-by-Step Build Process

1. Identity & Access Management

  Created Azure AD users
  Created security groups
  Assigned least-privilege RBAC roles
  Tested access from admin and limited-user accounts

2. Governance & Compliance

  Created and assigned an Azure Policy
  Tested resource deployment against allowed/denied rules
  Viewed compliance results

3. Networking

  Created a virtual network (VNet)
  Added two subnets (Production + Management)
  Applied NSG rules to restrict inbound/outbound traffic

4. Compute

  Deployed a free-tier Linux VM
  Configured basic security
  Connected using SSH/RDP
  Installed VM extensions 

5. Storage
  Created a Storage Account
  Configured containers
  Generated SAS tokens
  Enabled private access

6. Monitoring

  Created an Azure Monitor dashboard
  Enabled VM metrics
  Configured an alert rule for VM Creation/Deletion, Storage creation/deletion, & VM CPU Percentage

7. Backup

  Enabled VM Backup
  Triggered an on-demand backup
  Validated restore options



## AZ-104 Skills Demonstrated

Identity & Governance

  ✔ Azure AD Administration

  ✔ RBAC
  
  ✔ Azure Policy
  
  ✔ Resource organization



Networking

  ✔ VNets, Subnets
  
  ✔ NSG rules
  
  ✔ Basic routing concepts



Compute
 
  ✔ Deploying and securing VMs
  
  ✔ VM extensions
  
  ✔ VM backups


  
Storage

  ✔ Containers
  
  ✔ Access control (SAS)
  
  ✔ Redundancy options



Monitor

  ✔ Metrics
  
  ✔ Alerts
  
  ✔ Dashboards




  ## Validation Tests

During validation, the following were tested:

  - RBAC role restrictions working as expected
  - NSG blocking traffic correctly
  - Vnet Peering is successful
  - Azure Policy Denies unsupported VM Deployment 
  - VM successfully deploys and connects
  - Alerts triggered
  - Backup can be restored




## Screenshots 
 My own screenshots as I completed each step:

✔ RBAC role restriction - Validation Test Complete
![RBAC Validation Test](https://github.com/user-attachments/assets/cdb85cec-525d-43db-984c-0586a59553c0)

✔ VM successfully deploys and connects - Validation Test Complete
![VM Deployment Validation Test](https://github.com/user-attachments/assets/f55d9952-f432-4d80-83e3-b06b3af9c6d3)

✔ Vnet Peering is successful - Validation Test Complete
![Vnet Peering Validation Test (Hub-Spoke)](https://github.com/user-attachments/assets/68f16ac6-7ac1-4222-8da1-2252bdbdc198)

✔ NSG Rule blocking traffic correctly
![NSG Rule List](https://github.com/user-attachments/assets/4dbcbf25-774a-43d4-ac93-2b15d700ac96)
![NSG Deny](https://github.com/user-attachments/assets/c3029315-8c52-4d00-9bc5-8852aa87bf4e)

✔ Backup completed - Validation Test Complete
![Backup Validation Test](https://github.com/user-attachments/assets/5b8c0da3-bb3a-4dfe-8df6-7257f33a6e76)

✔ Azure Policy Denies unsupported VM Deployment - Validation Test Complete
![Json Rule](https://github.com/user-attachments/assets/8b4ee81b-f132-4606-9295-c6b9c56d046f)
![VM Creation Denied](https://github.com/user-attachments/assets/aa22fec4-7062-4966-b022-fb446ec90fa1)
![policy compliance](https://github.com/user-attachments/assets/3c6eb45f-d0db-4b25-869b-a7ab9c26a636)

✔ Alerts triggered - Validation Test Complete
![AlertRule List](https://github.com/user-attachments/assets/4cc39d8c-29e7-4ddc-88cb-c61c3eee3c51)
![Alert Confirmation](https://github.com/user-attachments/assets/9e425546-b186-492f-8f8b-3700bc33ea7f)





## Conclusion
This project shows I can perform the foundational skills required to manage Azure environments and aligns directly with the AZ-104 Administrator certification. It demonstrates real hands-on experience building a small cloud environment using Azure best practices.

