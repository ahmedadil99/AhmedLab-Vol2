# AhmedLab-Vol2
<img width="517" height="423" alt="image" src="https://github.com/user-attachments/assets/4f29080a-e791-4da6-9085-dcd74dd86980" />

AhmedLab is my hands-on home lab for learning infrastructure and cyber security
Current focus: Documenting domain, networking, and firewall fundamentals before expanding towards Wazuh. 
The above Network diagrams shows the Windows domain joined VM's conected to Host network, and one of the VM which is now set behind the firewall



                                VM / device	Role and purpose
AhmedLab-DC	Windows Server 2025 — domain controller for corp.ahmedlab.test, providing Active Directory and DNS.
AhmedLab-APP01	Windows Server 2025 — application/utility server, running DHCP and ManageEngine ADManager Plus.
WS002	Windows 11 — client workstation used to test network connectivity and, later, security monitoring.
OPNsense	Firewall VM — provides the lab's firewall and routing practice between its WAN and LAN networks.
Ubuntu / Wazuh	Planned — SIEM server for collecting and investigating security events from monitored machines.
