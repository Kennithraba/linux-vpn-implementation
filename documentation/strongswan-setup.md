# strongSwan IKEv2/IPsec VPN Implementation

[Return to Project Overview](../README.md)

## Overview

This technical walkthrough documents the installation, configuration, and operation of a certificate-authenticated IKEv2/IPsec VPN connection between AlmaLinux and Linux Mint.

This implementation was completed as part of the final project for CYB340 - Advanced Linux Administration at ECPI University in August 2026.

## Lab Environment

| Component | Configuration |
| --- | --- |
| VPN Server | AlmaLinux |
| VPN Client | Linux Mint |
| Virtualization | Oracle VirtualBox |
| Authentication | X.509 Certificates |
| Cryptography | 4096-bit RSA |
| Certificate Management | OpenSSL |
| Key Exchange | IKEv2 |
| VPN Protocol | IPsec |
| Configuration Interface | swanctl |

## 1. AlmaLinux Server Installation

### Install the EPEL Repository

The Extra Packages for Enterprise Linux (EPEL) repository was required to obtain the strongSwan package on AlmaLinux.

```bash
sudo dnf install epel-release
sudo dnf update
```

![EPEL repository installation](../Screenshots/epel-installation.png)

### Install strongSwan

Install strongSwan using the DNF package manager.

```bash
sudo dnf install strongswan
```

![strongSwan package installation](../Screenshots/strongswan-installation.png)

### Enable and Start strongSwan

Enable the service to start automatically at boot and initialize the service.

```bash
sudo systemctl enable strongswan
sudo systemctl start strongswan
```

![strongSwan service initialization](../Screenshots/strongswan-service.png)

The AlmaLinux server is now prepared for certificate generation and VPN configuration.

## 2. Certificate Authority Configuration

### Generate the CA Private Key

Generate a 4096-bit RSA private key using OpenSSL.

```bash
openssl genrsa -out ca.key 4096
```

### Generate the CA Certificate

Generate a self-signed X.509 certificate using the previously created CA private key.

```bash
openssl req -x509 -new -nodes -key ca.key -sha256 -days 3650 -subj "/CN=PAVPN-CA" -out ca.cert.pem
```


Verify private key file creation

```bash
ls
```

### Verify CA cert

Inspect cert using OpenSSL.

```bash
openssl x509 -in ca.cert.pem -text -noout
```
![Certificate authority verification](../Screenshots/ca-verification.png)

Verify the certificates attributes:

- Cert issuer and subject.
- certs valididty period.
- SHA-256 w/ RSA signature algorithm.
- 4096-bit RSA public key.

The CA will be rsponisble for signing the server and client certs used for certificate-based VPN authentication.

>**Note:** Private keys should be stored securely and must never be uploaded to a public repository, this was a lab environment from months ago and not for day-to-day use as it was purely educational.

## 3. Server Cert Generation

### Generate Server Private Key

Generate 4096-bit RSA private key for AlmaLinux VPN server

```bash
openssl genrsa -out server.key 4096
```

Identify internal IP address of AlmaLinux VM.

```bash
ip a
```

The IP address used in this lab environment was 192.168.100.245.

### Generate the Certificate Signing Request (CSR)

```bash
openssl req -new -key server.key -subj "/CN={your-VM's-IP-Here}" -out server.csr
```

### Configure the Subject Alternative Name (SAN)

```bash
sudo nano SAN.conf
```
The configuration would look like this:

```ini
subjectAltName = IP:{your-VM's-IP-Here}
keyUsage = digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
```

![Server SAN configuration](../Screenshots/server-san.png)

### Generate and Sign the Server Cert

Sign the server cert using the CA generated earlier.

```bash
openssl x509 -req -in server.csr -CA ca.cert.pem -CAkey ca.key -CAcreateserial -out server.cert.pem -days 3650 -sha256 -extfile SAN.conf
```

### Verify Server Cert

```bash
openssl x509 -in server.cert.pem -text -noout
```

![Server certificate verification](../Screenshots/server-certificate.png)

Verify the following:

- The issuer matches the CA.
- Subject matches server identity.
- SAN matches server IP.
- RSA public key is 4096 bits.

## 4. Client Cert Generation

The client cert and private key were generated on the AlmaLinux VM for later transfer to Linux Mint VPN client.

### Generate Client Private Key

Generate 4096 RSA private key for the VPN client.

```bash
openssl genrsa -out client.key 4096
```

### Generate the Client CSR

```bash
openssl req -new -key client.key -subj "/CN=LinuxMint" -out client.csr
```

### Configure Client SAN

Create client SAN config file.

```bash
sudo nano client_SAN.conf
```

The config used for the lab:

```ini
subjectAltName = DNS:LinuxMint
keyUsage = digitalSignature
extendedKeyUsage = clientAuth
```

The client identity should correspond with the identity used in the VPN connection configuration.

### Generate and Sign the Client Cert

Sign the client cert with the CA previously generated.

```bash
openssl x509 -req -in client.csr -CA ca.cert.pem -CAkey ca.key -CAcreateserial -out client.cert.pem -days 3650 -sha256 -extfile client_SAN.conf
```

### Verify the Client cert

```bash
openssl x509 -in client.cert.pem -text -noout
```

![Client certificate verification](../Screenshots/client-certificate.png)

Verify the following:

- Issuer matches CA.
- Subject matches Client Identity.
- SAN matches configured client Identity.
- RSA public key is 4096 bits.
- Extended key usage specifies client authentication.

The required certs and keys have now been generated for server and client VPN configurations.

## 5. AlmaLinux VPN Configuration

### Copy Certs and Private Key

Copy generated certs and server private key into their respective directories.

```bash
sudo cp client.cert.pem /etc/strongswan/swanctl/x509/
sudo cp server.cert.pem /etc/strongswan/swanctl/x509/
sudo cp ca.cert.pem /etc/strongswan/swanctl/x509ca/
sudo cp server.key /etc/strongswan/swanctl/private/
```

Restrict access to server private key.

```bash
sudo chmod 600 /etc/strongswan/swanctl/private/server.key
```

### Configure swanctl.conf

Open the strongSwan Config file.

```bash
sudo nano /etc/strongswan/swanctl/swanctl.conf
```

The following configuration was used in the lab environment. Replace the IP address placeholders with the IP address of the AlmaLinux VPN server.

```ini
connections {
    ikev2-vpn {
        version = 2
        proposals = aes256-sha256-modp2048

        local_addrs = {your-VM-IP-Here}

        local {
            auth = pubkey
            certs = server.cert.pem
            id = {your-VM-IP-Here}
        }

        remote_addrs = %any

        remote {
            auth = pubkey
            id = LinuxMint
        }

        children {
            child1 {
                esp_proposals = aes256-sha256-modp2048
                local_ts = 0.0.0.0/0
                remote_ts = 0.0.0.0/0
            }
        }
    }
}
```

![AlmaLinux server configuration](../Screenshots/server-configuration.png)

The config establishes the following:

- IKEv2 as key exchange protocol.
- AES-256 encryption.
- SHA-256 integrity protection.
- MODP 2048 Diffie-Hellman group.
- Cert-based authentication.
- LinuxMint as expected remote client identity,

### Restart strongSwan

```bash
sudo systemctl restart strongswan
```

### Load certs, keys, and configs

```bash
sudo swanctl --load-all
```

![Successfully loaded server configuration](../Screenshots/server-configuration-loaded.png)

Verify required certs, private key, and VPN connection config's were successfully loaded.

### Verify Loaded certs

```bash
sudo swanctl --list-certs
```
![Loaded strongSwan certificates](../Screenshots/certificate-listing.png)

Verify server cert, Client cert, and CA cert are listed with their respective identities and validity periods.

The AlmaLinux server is now configured and prepared for the Linux Mint client implementation.

> **Note:** The traffic selector 0.0.0.0/0 was used for this specific lab environment. Traffic selectors can be changed to match desired IP addresses or subnets based on network requirements.

## 6. Linux Mint Client Installation

Unlike AlmaLinux, Linux Mint uses APT package manger, additional packages ae required to support swanctl config interface.

### Install strongSwan

```bash
sudo apt install strongswan
```

### Install swanctl

```bash
sudo apt install strongswan-swanctl
```
![Linux Mint swanctl installation](../Screenshots/swanctl-installation.png)

### Install aditional Plugins

```bash
sudo apt install libstrongswan-standard-plugins libstrongswan-extra-plugins
```

### Back up original config

```bash
sudo cp /etc/swanctl/swanctl.conf /etc/swanctl/swanctl.bck
```

### Transfer Certs and Client Private Key

Transfer the required certs and client private key from the AlaLinux VM to the Linux Mint VM using SCP.

Replace Server_User and Server_IP with appropriate username and IP of AlmaLinux VM.

```bash
scp SERVER_USER@SERVER_IP:~/ca.cert.pem .
scp SERVER_USER@SERVER_IP:~/client.cert.pem .
scp SERVER_USER@SERVER_IP:~/client.key .
```

Verify successful file transfers

```bash
ls
```

### Move Certs and Private Key

Move transferred files into respective dir's.

```bash
sudo mv client.key /etc/swanctl/private/
sudo mv client.cert.pem /etc/swanctl/x509/
sudo mv ca.cert.pem /etc/swanctl/x509ca/
```

Restrict access to client private key.

```bash
sudo chmod 600 /etc/swanctl/private/client.key
```

Linux Mint VM is now ready for VPN connection configs.

>**Note:** Package availability, service names, and config dir's vary between Linux distros and strongSwan versions.

## 7. Linux Mint VPN Config's

### Configure swanctl.conf

Open Linux Mint swanctl.conf file.

```bash
sudo nano /etc/swanctl/swanctl.conf
```

Client config is similar to server config, but local and remote identities are reversed.

Replace SERVER_IP w/ internal IP of AlmaLinux VPN server.

```ini
connections {
    ikev2-vpn {
        version = 2
        proposals = aes256-sha256-modp2048

        local_addrs = %any

        local {
            auth = pubkey
            certs = client.cert.pem
            id = LinuxMint
        }

        remote_addrs = SERVER_IP

        remote {
            auth = pubkey
            id = SERVER_IP
        }

        children {
            child1 {
                local_ts = 0.0.0.0/0
                remote_ts = 0.0.0.0/0
                esp_proposals = aes256-sha256-modp2048
            }
        }
    }
}
```

![Linux Mint client configuration](../Screenshots/client-configuration.png)

### Load Certs, Keys, and Configs.

```bash
sudo swanctl --load-all
```
Verify Client cert, CA cert, Private Key, and VPN connection configs are successfully loaded.

Linux Mint client is now configured & ready for VPN connection with the AlmaLinux Server.

## 8. IPsec Connection Verification

With the certs, private keys, and VPN configs loaded on both VM's, VPN connection can now start from the Linux Mint Client.

### Initiate the VPN Connection

```bash
sudo swanctl --initiate --child child1 --ike ikev2-vpn
```

![Successful IKEv2/IPsec VPN connection](../Screenshots/ipsec-connection.png)

### Verify Successful Connection

The output demonstrates successful VPN establishment between the Linux Mint client and AlmaLinux server.

Key indicators of successful connection establishment include:

- Successful cert-based authentication.
- IKE Security Association (IKE SA) establishment.
- CHILD Security Association (CHILD SA) establishment.
- Successful negotiation of cryptographic parameters.
- Successful IPsec connection initiation.

### Additional Verification

Active Security Associations can also be inspected using:

```bash
sudo swanctl --list-sas
```
Successful establishment of the IKE SA and CHILD SA demonstrated that both endpoints were configured to authenticate and establish an IPsec connection.

## 9. Security Considerations

This implementation was conducted within an isolated Virtualized lab environment for educational purposes and not intended for production use.

For production implementations, additional security considerations should include:

- Secure storage and restricted access to private keys.
- Protection of the CA.
- Appropriate cert validity periods and renewal procedures.
- Certificate revocation management.
- Restricting traffic selectors based on network requirements.
- Appropriate firewall configs and access restrictions.
- Regular software updates and security patches.
- Monitoring VPN connections and authentication logs.

This concludes the implementation of strongSwan within the dedicated lab environment. This project demonstrated certificate-based authentication, PKI management, IKEv2/IPsec VPN configuration, and Linux administration across multiple distributions. Similar implementations can be adapted for production environments with appropriate security considerations, configurations, and testing.

---

[Return to Project Overview](../README.md)
