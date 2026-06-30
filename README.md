# Oracle Pluggable Database (PDB) Administration

## 1. Assignment Overview
This repository contains the practical implementation of Oracle Multitenant Architecture management, focusing on provisioning, lifecycle management, user control, and container verification in Oracle 21c.

## 2. Oracle Environment
- Oracle Database Version: Oracle Database 21c Express Edition / Enterprise Edition
- Operating System: Windows 11
- Tools Used: SQL*Plus, Oracle Enterprise Manager (OEM) Express, Git

## 3. Task Documentation
### Task 1: PDB & User Provisioning
- The pluggable database ga_pdb_31027_2025 was created from the seed database template.
- Context was toggled to the container to safely generate local user gadora_plsqlauca_31027_2025 with administrative permissions.

### Task 2: Isolation & Temporary PDB Lifecycle
- Managed isolation boundaries by instantiating ga_to_delete_pdb_31027_2025.
- Unmounted, closed, and permanently purged the container using drop criteria safely removing underlying block storage configurations.

### Task 3: Enterprise Manager Verification
- Connected to OEM Express dashboard confirming operational telemetry parameters, container states, and system metadata.

### Screenshots
![Temporary PDB Deletion](temporary_pdb_deletion.png)
![OEM Dashboard](oem_dashboard.png)

---
## 4. Challenges and Solutions
- Challenge: PDB status showing as MOUNTED upon initial creation or system reboot.
- Solution: Enforced container multi-state retention using ALTER PLUGGABLE DATABASE ALL OPEN; and structural state-saving queries to ensure continuous availability.

## 5. Lessons Learned
- Acquired distinct technical comprehension of Multi-tenant container architecture (CDB vs PDB dynamics).
- Mastered user isolation rules inside pluggable containers and structural automated cleanups.

## 6. Integrity Statement
I confirm that this assignment represents my own practical work, screenshots, and documentation. All external resources consulted have been properly acknowledged.
