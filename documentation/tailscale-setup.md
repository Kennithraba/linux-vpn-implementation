# Tailscale VPN Implementation and Secure Remote Administration

[Return to Project Overview](../README.md)

## Overview

This technical walkthrough documents the installation, configuration, and operation of Tailscale accross Linux Mint and Ubunty VM's.

The implementation demonstrates encrypted network communication using WireGuard, device registration, and secure remote administration using Tailscale SSH.

This implementation was competed as part of the final project for CYB340 - Advanced Linux Administration at ECPI University in August 2026.

## Lab Environment

| Component | Configuration |
| --- | --- |
| Primary Endpoint | Linux Mint |
| Secondary Endpoint | Ubuntu |
| Virtualization | Oracle VirtualBox |
| VPN Service | Tailscale |
| VPN Protocol | WireGuard |
| Network Architecture | Mesh VPN |
| Authentication | Account-based authentication |
| Remote Administration | Tailscale SSH |
| Access Methods | Browser-based SSH and Terminal SSH |

## 1. Linux Mint Installation and Registration

Tailscale was implemented as an alternative VPN solution following the successful strongSwan implementation.

### Install Tailscale

Install Tailscale on the Linux Mint VM using the installation script.

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

![Linux Mint Tailscale installation](../Screenshots/tailscale-mint-installation.png)

### Initialize Tailscale

```bash
sudo tailscale up
```

The command provides an authentication URL used to register the device with the Tailscale account.

### Register Linux Mint

Open the authentication URL in a web browser, authenticate using the associated Tailscale account, and approve the device registration.

![Linux Mint Tailscale registration](../Screenshots/tailscale-mint-registration.png)

The Linux Mint VM is now in the Tailscale network, aka tailnet.

>**Note:** Authentication URLs, authentication keys, and account creds should never be included in public docs.

## 2. Tailscale SSH config

As Linux mint is registered on tailnet, Tailscale SSH can be enabled to support secure remote administration.

### Enable Tailscale SSH

```bash
sudo tailscale set --ssh
```

Tailscale SSH allows authorized devices and users on tailnet to establish SSH connections based on configured access policies.

This removes the need to manually distribute SSH public keys for Tailscale-managed SSH authentication.

The Linux Mint VM is now configured to accept authorized Tailscale SSH connections.

## 3. Browser-Based SSH Verification

Verify remote administration capabilities, SSH connection should be established on the browser via Tailscale web interface.

### Establish Browser-Based SSH Connection

1. Access the Tailscale Administration console.
2. Locate registered Linux Mint device.
3. Select SSH connection option.
4. Specify Linux Mint username.
5. Authenticate and establish SSH session.

### Verify Remote Access

Execute command within established SSH session to verify access to Linux Mint VM.

```bash
ls
```

![Successful browser-based SSH connection](../Screenshots/Tailscale-browser-ssh.png)

The successful execution of the command demonstrated remote terminal access to the Linux Mint VM through the Tailscale web interface, allowing authorized users to remotely administer the VM from a supported web browser.

## 4. Ubuntu Installation & Registration

To demonstrate remote administration between separate Linux distributions, Ubuntu Vm was used paired with Linux Mint for this example.

### Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

![Ubuntu Tailscale installation](../Screenshots/tailscale-ubuntu-installation.png)

### Initialize Tailscale

```bash
sudo tailscale up
```

### Register Ubuntu

Open authentication URL in web browser, authenticate using the same Tailscale account, and approve device registration.

![Ubuntu Tailscale registration](../Screenshots/tailscale-ubuntu-registration.png)

### Enable Tailscale SSH

```bash
sudo tailscale set --ssh
```

Both Linux Mint and Ubuntu now are registered on the same tailnet and configured to support SSH connection through Tailscale.

## 5. Hostname-Based SSH Verification

Both VM's registered on tailnet, SSH connection will now be initiated from VM to VM using hostnames.

### Initiate SSH connection

Replace MINT_HOSTNAME with registered hostname of the desired VM

```bash
ssh MINT_HOSTNAME
```

Verify remote host identity and complete required authentication.

### Verify Remote Administration

Execute command within established SSH session

```bash
ls
```
![Successful hostname-based SSH connection](../Screenshots/tailscale-hostname-ssh.png)

This lab demonstrates the ease of VPN configuration and secure remote administration through Tailscale compared to the manual PKI and VPN configuration required by strongSwan. Tailscale also supports multiple operating systems, including Linux, Windows, and macOS, allowing for remote connectivity across different platforms.

## 6. Security Considerations

This implementation was conducted within a virtualized lab environment for educational purposes.

For production implementations, additional security considerations should include:

- MFA.
- Access control policies following principle of least privilege.
- Monitoring registered users and devices.
- Removing unauthorized or unused devices.
- Secure management of authentication keys and credentials.
- Regular software updates and security patches.
- Monitoring remote access and authentication logs.

  Unlike strongSwan, Tailscale simplifies VPN administration by automatically managing cryptographic keys and using identity-based access policies.

  This concludes the implementation of Tailscale within the dedicated lab environment. This project demonstrated nesh VPN configuration, device registration, encrypted network communication, and secure remote administration across multipl Linux Distros.

  ---

  [Return to Project Overview](../README.md)
