# ServiceNow ITSM Lab — Zurich Release

## Overview

A self-directed home lab simulating real enterprise IT Service Management workflows using a live ServiceNow Personal Developer Instance (PDI). This lab covers incident management, service request fulfillment, change management, user administration, and knowledge base creation — core skills required for IT Support, Service Desk, and Systems Administration roles.

---

## Environment

| Component | Details                                      |
| --------- | -------------------------------------------- |
| Platform  | ServiceNow Personal Developer Instance (PDI) |
| Version   | Zurich Release (Latest)                      |
| Instance  | dev318946.service-now.com                    |
| Lab Type  | Self-directed / Home Lab                     |

---

## What Was Built

### 1. Incident Management

Simulated the full incident lifecycle — open, assign, resolve, and close — across 3 real-world IT scenarios:

| Incident   | Short Description                                  | Category | Priority     | Resolution                                      |
| ---------- | -------------------------------------------------- | -------- | ------------ | ----------------------------------------------- |
| INC0010002 | User unable to log in — suspected expired password | Software | 3 - Moderate | Password reset via Active Directory             |
| INC0010003 | User unable to connect to VPN from home            | Network  | 3 - Moderate | VPN credentials reset and MFA re-enrolled       |
| INC0010004 | New employee unable to access Microsoft 365 email  | Software | 3 - Moderate | Microsoft 365 license assigned via Admin Center |

Each incident was created with full categorization, impact/urgency scoring, assignment group routing, and documented resolution notes — mirroring real L1 service desk workflows.

![Incident Form](screenshots/01-incident-password-reset.png)
![Incident Resolved](screenshots/02-incident-vpn-issue.png)
![Incident M365](screenshots/03-incident-m365-email.png)

---

### 2. Service Request Management

Used the ServiceNow Service Catalog to fulfill two hardware and software requests — simulating IT asset assignment during employee onboarding:

| Request | Item                                        | Category | Details                                             |
| ------- | ------------------------------------------- | -------- | --------------------------------------------------- |
| REQ001  | Standard Laptop — Lenovo ThinkPad x1 Carbon | Hardware | New employee onboarding — M365, VPN, security tools |
| REQ002  | Microsoft Access                            | Software | Software installation request                       |

![Service Catalog](screenshots/04-service-request-laptop.png)
![Software Request](screenshots/05-service-request-software.png)

---

### 3. Change Management

Created a Normal change request following the full ITIL change management workflow — New → Assess → Authorize → Scheduled → Implement → Review → Closed:

| Change     | Short Description                                       | Type   | Priority     | Risk   |
| ---------- | ------------------------------------------------------- | ------ | ------------ | ------ |
| CHG0030001 | Windows 10 security patch deployment — all workstations | Normal | 3 - Moderate | Medium |

**Justification:** Critical security vulnerabilities identified in Microsoft February 2026 security bulletin requiring immediate patch deployment.

**Implementation Plan:**

1. Back up all critical systems
2. Deploy patches to test group first
3. Monitor for 1 hour
4. Deploy to all workstations after-hours
5. Verify successful installation
6. Document results and close change request

![Change Request](screenshots/06-change-request-patch.png)

---

### 4. User Administration

Created 3 simulated end users across different departments to support realistic ticket scenarios:

| User ID   | Full Name     | Title                 | Department |
| --------- | ------------- | --------------------- | ---------- |
| a.johnson | Alice Johnson | IT Support Specialist | IT         |
| b.smith   | Bob Smith     | HR Manager            | HR         |
| c.white   | Carol White   | Finance Analyst       | Finance    |

![Users Created](screenshots/07-users-created.png)

---

### 5. Knowledge Base

Created and published a Knowledge Base article documenting a common L1 resolution procedure:

**Article:** KB0010001 — How to Reset an Expired User Password in Active Directory

**Content covers:**

- Issue identification
- Step-by-step resolution procedure
- Prevention guidance referencing GPO_PasswordPolicy

This mirrors the KBA maintenance responsibilities listed in enterprise service desk roles — ensuring common issues are documented for self-service and team reference.

![KB Article](screenshots/08-kb-article.png)

---

## Key Concepts Demonstrated

- Full incident lifecycle management — create, categorize, assign, resolve, close
- Impact and urgency matrix for priority calculation
- Service catalog fulfillment for hardware and software requests
- ITIL-based change management workflow with justification and implementation planning
- User provisioning and administration across an ITSM platform
- Knowledge base article creation for common IT procedures
- SLA-aware ticket documentation and resolution notes
- Understanding that user provisioning spans multiple platforms — AD, Entra ID, and ServiceNow require independent but consistent user management

---

## Real World Relevance

ServiceNow is the industry standard ITSM platform used by enterprises and MSPs globally. The workflows practiced in this lab directly map to daily L1 service desk responsibilities:

| Lab Task                         | Real World Equivalent                               |
| -------------------------------- | --------------------------------------------------- |
| Creating and resolving incidents | Handling help desk calls and tickets                |
| Service catalog requests         | Processing hardware and software orders             |
| Change requests                  | Submitting and tracking planned IT changes          |
| KB articles                      | Maintaining team knowledge base and runbooks        |
| User management                  | Onboarding and offboarding employees across systems |

---

## Status

- [x] ServiceNow PDI provisioned (Zurich release)
- [x] Incident Management — 3 incidents created and resolved
- [x] Service Request Management — 2 catalog items fulfilled
- [x] Change Management — 1 normal change request submitted
- [x] User Administration — 3 users created
- [x] Knowledge Base — 1 article published (KB0010001)

---

## Next Steps

- Connect to Lab 05 — Hybrid AD + Entra ID Connect
- Explore ServiceNow Flow Designer for automated workflows
- Practice ITIL Change Advisory Board (CAB) approval process

---

## Related Labs

- [Lab 01 — Azure Entra ID IAM Lab](https://github.com/Arsh-Singh23/Azure-Entra-ID-IAM-Lab)
- [Lab 02 — Active Directory Home Lab](https://github.com/Arsh-Singh23/Active-Directory-Home-Lab)
