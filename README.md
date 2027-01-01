# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
* The problem in this project was related to a fictional company called Northstar Medical Group (NMG). MNG had a poorly managed Active Directory environment due to mismanagement by its previous Managed Service Provider (MSP). User accounts were created manually without a standardized process, departments lacked organizational structure, and access permissions were inconsistent. Employee onboarding and offboarding were inefficient, with some former employees' accounts remaining active for months. These issues created significant security risks, including unauthorized access to sensitive healthcare information and potential HIPAA compliance violations.

## Solution Overview
* I rebuilt Northstar Medical Group's Active Directory environment from scratch by creating a new domain, NMG.com, and configuring a domain controller. I designed a structured Organizational Unit (OU) hierarchy for four department: Finance, HR, IT, and Operations. I created department-specific security groups and implemented a flat RBAC model to manage access based on departmental responsibilities. I provisioned 15 user accounts, placed them in their appropriate OUs, and assigned them to the corresponding security groups following the principle of least privilege. I also investigated and resolved a simulated access-related support ticket, correcting an employee's OU placement and security group membership to align with her job responsibilities.

## Video Walkthrough
https://www.loom.com/share/80feeb323e994b0d979633abd2b4a0e1

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Designed four departmental OUs and four corresponding security groups to establish a structured access management environment.
* Successfully provisioned 15 user accounts and assigned appropriate departmental security group memberships.
* Implemented a flat RBAC model to support the principle of least privilege.
* Investigated, resolved, and documented a simulated user access incident, including root cause analysis and verification of corrective changes.



