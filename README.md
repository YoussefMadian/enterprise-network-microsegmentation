# Enterprise Network Microsegmentation | Palo Alto NGFW & Cisco Core Switching

**Project period:** April - May 2026  
**Domain:** Network Security, Segmentation, Enterprise Switching

## Project overview

Implemented service-based network segmentation using Cisco switching and a Palo Alto next-generation firewall. The project separated systems into dedicated VLANs and subnets and introduced policy-controlled communication between network segments.

## Objectives

- Separate enterprise workloads and services into logical security zones.
- Apply least-privilege inter-segment access controls.
- Reduce unnecessary east-west communication and lateral movement exposure while preserving required application connectivity.

## Technology stack

| Component | Technology |
| --- | --- |
| Internal firewall | Palo Alto NGFW |
| Switching | Cisco core and access switches |
| Segmentation | IEEE 802.1Q VLANs and trunks |
| Layer 3 | Firewall subinterfaces and inter-VLAN routing |
| Enforcement | Security zones and firewall policies |
| Supporting services | DHCP, DNS and enterprise application connectivity |

## Conceptual architecture

~~~mermaid
flowchart TB
    U[User segment] --> C[Cisco switching]
    A[Application segment] --> C
    S[Service segment] --> C
    C <-->|802.1Q trunks| F[Palo Alto NGFW]
    F --> P[Zone-based security policies]
    P --> X[Permitted inter-segment flows]
~~~

The diagram represents the generic design principle, not the actual production network.

## Implementation

1. Assessed required application and service communication before defining logical segments.
2. Organized dedicated VLANs and subnet requirements by workload or service function.
3. Configured Cisco switching and VLAN trunks for the required segmentation.
4. Implemented firewall interfaces, routing and security-zone boundaries.
5. Applied firewall policies to permit necessary inter-segment access and restrict unnecessary communication.
6. Migrated workloads within the approved scope and investigated connectivity issues.

## Validation approach

Representative checks include verifying VLAN and trunk consistency, gateway connectivity, DHCP and DNS operation, application dependencies, firewall policy decisions and controlled rollback readiness.

## Results

- Established service-based network separation within the implemented scope.
- Moved inter-segment enforcement to defined firewall policy boundaries.
- Improved control and visibility of east-west communication.
- Reduced the potential for unmanaged lateral connectivity by design. No unverified reduction percentage is claimed.

## Confidentiality

This sanitized portfolio case study excludes actual VLAN IDs, addresses, topology, device names, firewall rules, configuration exports, application inventories and internal screenshots.
