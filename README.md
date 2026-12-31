<img width="1010" height="626" alt="image" src="https://github.com/user-attachments/assets/0581c585-39d9-46be-aa88-fd4470c0cf66" /># AhmedLab-Vol2
<img width="517" height="423" alt="image" src="https://github.com/user-attachments/assets/4f29080a-e791-4da6-9085-dcd74dd86980" />

AhmedLab – Volume 1
Windows Server Infrastructure & Security Home Lab
**1. Project overview**
Objective: Build a practical Windows infrastructure and cybersecurity lab using VMware Workstation.

A short introduction covering:
- Windows Server 2025 environment.
- Active Directory and domain management.
- DHCP and network routing.
- Group Policy and access management.
- OPNsense firewall.
- Wazuh security monitoring.


                                VM / device	Role and purpose
> AhmedLab-DC	Windows Server 2025 — domain controller for corp.ahmedlab.test, providing Active Directory and DNS.
> AhmedLab-APP01	Windows Server 2025 — application/utility server, running DHCP and ManageEngine ADManager Plus.
> WS002	Windows 11 — client workstation used to test network connectivity and, later, security monitoring.
> OPNsense	Firewall VM — provides the lab's firewall and routing practice between its WAN and LAN networks.
> Ubuntu / Wazuh	Planned — SIEM server for collecting and investigating security events from monitored machines.


                                  **Tasks Accomplished:**

01. Active Directory

<img width="1010" height="626" alt="image" src="https://github.com/user-attachments/assets/97fe7100-d45c-4543-b082-84f6863c2c87" />

- Installed and configured Windows Server 2025.                
- Created the corp.ahmedlab.test domain.
- Created users, security groups and OUs.
- Tested domain joining and authentication.
 
02. Group Policy & Access
- Created and tested GPOs.
- Configured local administrator access through AD groups.
- Tested UAC elevation.
- Configured departmental NTFS permissions.

03. DHCP & Networking
- Configured DHCP on APP01.
- Created a scope for VMnet10.
- Tested address allocation.
- Configured and tested network connectivity and routing.

04. OPNsense Firewall - Operational

<img width="669" height="713" alt="image" src="https://github.com/user-attachments/assets/4d49625c-38e2-410c-81c7-9ac422363360" />

- Deployed OPNsense.
- Established the firewall environment.
- Prepared for network segmentation and traffic-control exercises.

05. Wazuh Security Monitoring

<img width="925" height="513" alt="image" src="https://github.com/user-attachments/assets/e6d29906-00e7-495d-8909-5867837b978a" />

- Deployed Wazuh 5.0 on Ubuntu 26.04.
- Installed Manager, Indexer and Dashboard.
- Successfully accessed the dashboard.
- Windows agent integration pending.
  
