# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
Northstar Medical Group is a fast-growing healthcare company whose previous MSP left their Active Directory environment unorganized. New employees were being onboarded manually with no consistent department structure, no Role-Based Access Control (RBAC), and zero audit trails. Because users were routinely given excessive, one-off permissions, the company faced serious privilege-creep and HIPAA compliance risks.

## Solution Overview
To fix their onboarding workflow, I rebuilt their identity environment from the ground up by setting up the NMG.com Active Directory domain on Windows Server. I organized departments into clean Organizational Units (OUs) and replaced individual permissions with a flat RBAC security group structure so new hires only get day-one access required for their role. I also investigated and resolved support ticket NMG-0047 after a user was provisioned with incorrect permissions.

## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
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
* Solved a mock ticket where a user was given the incorrect access!
* I fully documented my steps end-end

