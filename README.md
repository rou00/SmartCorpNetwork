Enterprise SmartCorp Network Infrastructure Lab
## Overview
This project simulates a secure SmartCorp network infrastructure using Cisco Packet Tracer.
The network was designed following real enterprise networking concepts including VLAN segmentation, Layer 3 switching, dynamic routing, network security policies, centralized services, and redundancy mechanisms.

The objective of this lab is to demonstrate practical networking, routing, switching, and security skills commonly used in enterprise environments.

## Network Architecture

## The infrastructure includes:
Layer 3 Core Switch
Multiple Access Switches
Edge Router connected to simulated ISP
Centralized DHCP/DNS/Web/FTP Servers
Multiple VLANs for department segmentation
Voice VLAN for IP Phones
STP Redundancy between switches

## VLAN Structure
VLAN	Department
10	Admin-Finance
20	Sales
30	IT Support
50	Servers
60	Voice / IP Phones

## Implemented Technologies
 ## VLAN Segmentation
Logical network separation by department
Reduced broadcast domains
Improved security and management
 ## Inter-VLAN Routing
Configured using a Layer 3 Switch (SVI)
Routing enabled with:
ip routing
  ## Dynamic Routing (OSPF)
OSPF Area 0 configured between Core Switch and Edge Router
Automatic route exchange
Enterprise-oriented routing design
  ## NAT / PAT
Internet access simulated using PAT overload
Internal private IP addresses translated to public IP
  ## DHCP Centralization + DHCP Relay
Central DHCP Server deployed in Server VLAN
VLAN interfaces configured with:
ip helper-address
  ## ACL Security Policies

Implemented extended ACLs to enforce security rules between departments:

Sales VLAN denied access to Servers VLAN
Admin VLAN denied access to Sales VLAN
IT VLAN granted full administrative access
SSH restricted to IT administrators

 ## SSH Secure Remote Management
SSH enabled on network devices
Local user authentication configured
Telnet disabled

 ## STP Redundancy
Multiple trunk links configured between switches
Spanning Tree Protocol prevents Layer 2 loops
Automatic failover capability tested
  ## Voice VLAN
IP Phones deployed using dedicated Voice VLAN
Simulated enterprise VoIP architecture
 ## DNS and Web Services

Internal services deployed:

DNS Server
Internal Web Server

## Security Features
Extended ACL filtering
SSH-only remote access
VLAN isolation
STP loop prevention
Department segmentation
Controlled server access

## Network Testing Performed
Inter-VLAN connectivity
DHCP address assignment
NAT/PAT internet access
OSPF neighbor adjacency
ACL filtering validation
STP failover testing
DNS name resolution
Internal web access

## Technologies Used
Cisco Packet Tracer
Cisco Layer 2 & Layer 3 Switching
OSPF
NAT/PAT
ACL
DHCP
DNS
STP
SSH
VLANs


## Author
Rouane Abdelkrim
