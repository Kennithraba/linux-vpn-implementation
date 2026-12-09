# Linux VPN Implementation & Secure Remote Administration

## Overview

Final project in Advanced Linux Administration at ECPI consisted of making a technical walkthrough on installing, configuring, and operating two Linux services.

The services chosen for the project were two VPN services for secure and remote connections; strongSwan and Tailscale.

This project spanned through 3 different Linux distros, certificate-based authentication, Public Key Infrastructure (PKI), IPsec/IKEv2, and secure remote access through SSH.

**Project Duration:** One week, August 2026
**Course:** CYB340 - Advanced Linux Administration

## Project Objectives

- Implement certificate-authenticated IPsec VPN.
- create and configure a certificate authority (CA).
- Generate and verify server and client certificates.
- Configure secure remote administration utilizing Tailscale.
- Establish and verify successful VPN connections.
- Document the implementation process through a technical walkthrough.

## Lab Environment

### Virtualization Platform

  - Oracle VirtualBox
 
### Operating Systems

| Operating System | Purpose |
| --- | --- |
| AlmaLinux | strongSwan VPN server and certificate authority |
| Linux Mint | strongSwan VPN client and Tailscale endpoint |
| Ubuntu | Secondary Tailscale endpoint and SSH client |

### Tech and Tools

- strongSwan
- Tailscale
- OpenSSL
- IKEv2/IPsec
- X.509 certificates
- RSA cryptography (4096-bit keys)
- Secure Shell (SSH)
- Secure Copy Protocol (SCP)
- swanctl
- APT and DNF package managers
- systemctl

## Network Topology

### strongSwan VPN

```mermaid
flowchart LR
  A["AlmaLinux -VPN Server / CA"] <-->|IKEv2/IPsec| B["Linux Mint - VPN Client"]
```

the strongSwan implementation established a certificate-authenticated IPsec VPN connection between AlmaLinux and Linux Mint.

### Tailscale VPN

```mermaid
flowchart LR
  A["Ubuntu"] <-->|Tailscale VPN| B["Linux Mint"]
  C["Web Browser"] -->|Browser-based SSH| B
  A -->|Hostname-based SSH| B
```

Tailscale used secure remote administration through browser-based SSH and hostname-based SSH connections.

## strongSwan Implementation

The strongSwan implementation focused on establishing a certificate-authenticated IKEv2/IPsec VPN connection between AlmaLinux and Linux Mint.

### Implementation Process

1. Installed strongSwan and the required deendencies.
2. Generated a certificate authority (CA) using OpenSSL.
3. Generated 4096-bit RSA keys for the server and client.
4. Created, signed, and verified X.509 certificates.
5. Configured Subject Alternative Names (SANs).
6. Transferred the required certificates and client key using SCP.
7. Configured VPN connection parameters using swanctl.
8. Loaded certificates, keys, and connection configurations.
9. Initiated and verified the IPsec VPN connection.

### Connection Verification

A successful certificate-authenticated IPsec VPN connection was established between AlmaLinux and Linux Mint.

## Tailscale Implementation

Tailscale relies on establishing secure remote connectivity and demonstrating remote access through SSH.

### Implementation Process

1. Stopped and disabled strongSwan services prior to beginning Tailscale implementation.
2. Installed Tailscale on Linux Mint.
3. Authenticated and registered Linux Mint within the Tailscale network.
4. Enabled Tailscale SSH.
5. Established a browser-based SSH connection to Linux Mint.
6. Installed and configured Tailscale on Ubuntu.
7. Registered Ubuntu within the same Tailscale network.
8. Enabled Tailscale SSH on Ubuntu.
9. Established a hostname-based SSH connection from Ubuntu to Linux Mint.

### Connection Verification

Successful remote administration demonstrated via browser-based SSH and direct hostname-based SSH connectivity between Ubuntu and Linux Mint.

## Implementation Results

| Objective | Result | Status |
| --- | --- | --- |
| Certificate authority configuration | Successfully created via OpenSSL | Completed |
| Certificate-based authentication | Server & Client certs generated and verified | Completed |
| strongSwan VPN | IKEv2/IPsec connected | Completed |
| Tailscale VPN | Linux Mint and Ubuntu registered on same network | Completed |
| Browser-based SSH | Remote access to Linux Mint via browser | Completed |
|Hostname-based SSH | SSH connection from Ubuntu to Linux Mint | Completed |
| Technical documentation | walkthrough steps with screenshots | Completed |

Both VPN solutions were successfully implemented and demonstrated within the virtualized lab environment.

## Challenges and Lessons Learned

- This project was more challenging than initially anticipated when selecting the services to implement. The lab environment utilized dedicated network adapters, which limited my ability to use the host machine as a VPN server for its virtual machines.

- Following this limitation, I changed my approach and attempted to host the strongSwan VPN service on the AlmaLinux virtual machine.

- The initial strongSwan installation was unsuccessful. Although not included in the technical documentation, differences in package availability and installation methods across Linux distributions introduced complications with the strongSwan configuration.

- On the morning of the project's due date, I identified a discrepancy involving the legacy strongswan-starter configuration method and the required swanctl configuration interface. After removing the conflicting installation, installing the necessary packages, and completing the configuration, I successfully established a certificate-authenticated IKEv2/IPsec VPN connection.

This experience strengthened my understanding of Linux package management, dependency resolution, service configuration, virtual networking, and systematic troubleshooting across different Linux distributions.

## Technical Documentation

This project was submitted as a 29-page walkthrough documenting the installation process, configurations, certificate generations, and successful connection verification.

Supporting technical documentation and 19 sanitized screenshots are included within this repository.

### Implementation Walkthroughs

- [strongSwan IKEv2/IPsec VPN Implementation](documentation/strongswan-setup.md)
- [Tailscale VPN Implementation and Secure Remote Administration](documentation/tailscale-setup.md)
