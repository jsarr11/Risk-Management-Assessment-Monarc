# Home Office Risk Management Study (MONARC)

## Project Overview
This project presents a comprehensive risk management assessment for a professional software development home office. Using the **MONARC** open-source tool, the study analyzes threats to a complex infrastructure including Windows 11 workstations, virtualization layers (Docker/VMs), and Network Attached Storage (NAS).

## Methodology
The study is fully aligned with the **ISO/IEC 27005** standard and follows a four-stage process:
1.  **Context Establishment**: Defining the scope and security criteria.
2.  **Context Modelling**: Building a hierarchical asset tree.
3.  **Risk Evaluation & Treatment**: Identifying threats and formulating mitigation plans.
4.  **Final Monitoring**: Assessing the residual risk after treatments.

## System Architecture (The Asset Tree)
The environment was modeled into a detailed asset hierarchy to ensure 360-degree coverage:
*   **Human Factor**: The Software Developer as a single point of failure.
*   **Infrastructure**: Windows 11 Station, Docker containers, and Virtual Machines.
*   **Storage & Hardware**: NAS (critical data hub), Laptop, Docking Station, and Peripherals.
*   **Physical Layer**: The building/residence and physical documents.
*   **Networking**: A "flat" home network layout via a standard wireless router.

## Risk Analysis & Impacts
Assets were evaluated based on the **CIA Triad** (Confidentiality, Integrity, Availability). 
*   **Critical Findings**: 94 potential risks were identified. 
*   **Initial Status**: The system initially contained **43 High Risks** and **45 Medium Risks**.
*   **Key Vulnerability**: The lack of network segmentation (VLANs) was identified as a major factor for potential lateral movement.

## Mitigation & Treatment Strategy
Five strategic treatment groups were implemented to reduce the attack surface:
1.  **Network Safety**: Implementing Hardware Firewalls and VLANs.
2.  **Malware Protection**: Deploying EDR/Antivirus and BIOS locking.
3.  **Availability & Infrastructure**: UPS installation and preventive hardware monitoring.
4.  **Software Development**: Adopting DevSecOps practices and automated backups.
5.  **Human Factor**: MFA activation, BitLocker encryption, and the 3-2-1 backup rule.

## Results (Target Risk Map)
After implementing the proposed treatments, the risk profile was significantly improved:
*   **High Risks**: Reduced from **43 to 13**.
*   **Medium Risks**: Adjusted to **69** (due to the downgrading of high risks).
*   **Low Risks**: Increased to **12**, indicating a more shielded infrastructure.

## Repository Content
*   Full technical documentation in English.