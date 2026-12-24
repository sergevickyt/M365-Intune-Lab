# M365-Intune-Lab

Hands-on Microsoft 365 & Intune lab environment (MD-102).
Fictional company: **NovaTech**.

## Lab environment
- Microsoft 365 E5 trial tenant (Intune + Microsoft Entra ID P2 + Defender)
- Cloud-only setup, admin model built on least privilege

## 1. Tenant foundation (Day 1)
- Tenant + licensing (Microsoft 365 E5)
- RBAC admin model (least privilege): dedicated Intune / Helpdesk / Security Administrator accounts; Global Admin kept as break-glass
- MDM authority = Intune, MDM user scope = All
- Test user (Alice Martin, Finance) + security group (Finance-Users)

## 2. Device enrollment (Day 2)
- Windows: Microsoft Entra join during OOBE, then automatic Intune enrollment
- Verified join and management: dsregcmd /status (AzureAdJoined: YES + MdmUrl), Event Viewer (MDM OMA-DM session success)
- Android Enterprise: Managed Google Play connected (Intune to Google bridge); work profile (BYOD) enrollment via Company Portal
- Least privilege proven live: Helpdesk Admin can reset passwords but cannot manage MFA (requires Authentication Administrator)

## Screenshots
See /captures, organized by day:
- captures/01-foundation/ - Day 1
- captures/02-enrollment/ - Day 2

### Day 2 — Device enrollment

**Windows device enrolled in Intune**

![Windows device enrolled](captures/02-enrollment/01-windows-device-enrolled.png)

**Entra join + management verified (dsregcmd)**

![dsregcmd AzureAdJoined](captures/02-enrollment/02-dsregcmd-azureadjoined.png)

**MDM session success (Event Viewer, Event ID 209)**

![MDM session success](captures/02-enrollment/03-mdm-session-success.png)

**Managed Google Play connected**

![Managed Google Play connected](captures/02-enrollment/04-managed-google-play-connected.png)

**Least privilege — Helpdesk Admin cannot manage MFA**

![Least privilege MFA blocked](captures/02-enrollment/05-least-privilege-mfa-blocked.png)

## Skills demonstrated
Microsoft Intune, Microsoft Entra ID, RBAC & least privilege, device enrollment (Windows + Android), MDM troubleshooting, Microsoft 365 licensing
