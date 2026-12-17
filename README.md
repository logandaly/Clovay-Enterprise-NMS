# Clovay Enterprise Network Management System

## Project Overview

Clovay Consumer Products is a fictional consumer-goods manufacturing company that recently acquired a distribution business. This project presents a proposed enterprise Network Management System (NMS) designed to support operations across three locations:

- Corporate headquarters

- Manufacturing facility

- Distribution center

The primary objective is to improve network visibility, identify infrastructure problems earlier, and reduce operational disruptions.

## Enterprise Network Architecture

The proposed network includes:

- Three interconnected facilities using SD-WAN

- Two independent Internet service providers per location

- Redundant core switches and firewalls

- VLAN segmentation and dedicated management networks

- Separate monitoring infrastructure at each facility

- Additional segmentation for industrial operational technology (OT)

## Network Monitoring Solution

The proposal evaluates three NMS platforms:

- PRTG Enterprise Monitor

- SolarWinds Observability Self-Hosted

- Zabbix

**PRTG Enterprise Monitor** was selected for the proposed design based on monitoring capabilities, centralized visibility, scalability, and vendor support.

Monitoring technologies include SNMP for device health, ICMP for network reachability, and REST APIs for application-level monitoring.

## Security and Resilience

The design includes management VLAN isolation, role-based access control, multifactor authentication, centralized security logging, backup and recovery objectives, and a proposed failover architecture.

## Project Documentation

- [Complete NMS Proposal](proposal/Clovay-NMS-Implementation-Proposal.docx)

- [Supplementary Network Diagrams](diagrams/Clovay_Consumer_Products_Supplementary_Diagrams.pdf)

- [Network and Organizational Diagrams](diagrams/Clovay%20Consumer%20Products-%20NMS%20network%20and%20Organizational%20Diagrams.pdf)

- [PowerPoint Presentation](presentation/Clovay-NMS-Portfolio.pptx)

Additional individual network diagrams are available in the `diagrams/` directory.

## Project Scope

This is an educational enterprise network architecture and NMS implementation proposal. The network design, cost estimates, monitoring thresholds, and implementation timeline are planning assumptions and do not represent a live production deployment.

## Skills Demonstrated

Enterprise network design, network monitoring, SD-WAN architecture, VLAN segmentation, IT/OT security considerations, high-availability planning, technical documentation, and NMS product evaluation.


