# Windows Defender Policy Deployment via GPO

## Overview
This project demonstrates centralized deployment and management of Microsoft Defender Antivirus security policies using Group Policy Objects (GPO) in an Active Directory domain environment.

The objective was to configure enterprise-level security baselines and ensure consistent policy enforcement across all domain-joined systems.

---

## Lab Environment
- **Hypervisor:** VMware Workstation Pro 17  
- **Domain Controller:** Windows Server 2022  
  - Active Directory Domain Services (AD DS)
  - DNS Server  
- **Client Machine:** Windows 10 (Domain-joined)

---

## Technologies Used
- Group Policy Management (GPMC)
- Microsoft Defender Antivirus
- Active Directory Domain Services
- Windows Server 2022
- Windows 10
- VMware Workstation

---

## Policy Configuration
The following Microsoft Defender Antivirus settings were configured via Group Policy:

- Real-time protection: **Enabled**
- Cloud-delivered protection (MAPS): **Enabled**
- Automatic sample submission: **Enabled**
- Centralized policy enforcement using GPO

---

## Implementation Steps
1. Configured Windows Server 2022 as Domain Controller and DNS server  
2. Joined Windows 10 client to the domain  
3. Created a Group Policy Object named **Windows_Defender_Policy**  
4. Linked the GPO to the domain  
5. Configured Defender security settings in GPO Editor  
6. Forced policy update on client using `gpupdate /force`  
7. Verified policy application using `gpresult` and Windows Security  

---

## Verification
- Group Policy successfully applied on the client machine
- Microsoft Defender settings were enforced and managed by domain policy
- Client-side verification completed via:
  - `gpupdate /force`
  - `gpresult`
  - Windows Security dashboard

---

## Deliverables
- 📄 Professional project report (DOCX/PDF)
- 📦 Exported GPO backup (`WindowsDefenderPolicy.zip`)
- 📸 Configuration and verification screenshots

---

## Learning Outcomes
- Hands-on experience with Active Directory and Group Policy
- Understanding enterprise endpoint security enforcement
- Practical exposure to Windows Defender policy management
- Client-side policy validation and troubleshooting

---

## Author
**Tahjud Noor**  
B.Tech Computer Science Engineering  
Lovely Professional University
