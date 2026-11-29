<h1 align="center">Raspberry Pi Secure Remote Access VPN</h1>
<p align="center">
  <img width="658" height="330" alt="image" src="https://github.com/user-attachments/assets/1cbb1663-f723-42c1-8be2-30325057b87b" />
</p>

## Project Overview

This project implements a self-hosted remote-access VPN using a Raspberry Pi 5, PiVPN, and WireGuard. The objective was to securely access a private home network remotely without directly exposing remote desktop services to the public internet.  

The VPN provides an encrypted connection between a remote client device and the home network, allowing remote administration of a Windows desktop using RustDesk.  

This project demonstrates hands-on experience with VPN deployment, network configuration, port forwarding, secure remote access, Linux administration, and connectivity troubleshooting.  

## Table of Contents  
 - [Project Overview](#project-overview)
 - [Objectives](#objectives)
 - [Technologies Used](#technologies-used)
 - [Network Architecture](#network-architecture)
 - [Implementation](#implementation)
     - 1. [Preparing Raspberry Pi OS](#1-preparing-raspberry-pi-os)
       2. [Installing and Configuring PiVPN](#2-installing-and-configuring-pivpn)
       3. [Generating and Configuring VPN Client Profiles](#3-generating-and-configuring-vpn-client-profiles)
       4. [Configuring Router Port Forwarding](#4-configuring-router-port-forwarding)
       5. [Establishing a Remote VPN Connection](#5-establishing-a-remote-vpn-connection)
       6. [Configuring RustDesk for Remote Desktop Access](#6-configuring-rustdesk-for-remote-desktop-access)
 - [Testing and Validation](#testing-and-validation)
 - [Project Outcome](#project-outcome)
 - [Security Considerations](#security-considerations)
 - [Security Limitations](#security-limitations)
 - [Future Improvements](#future-improvements)
      
## Objectives

- Deploy a self-hosted VPN server using a Raspberry Pi 5.
- Configure WireGuard through PiVPN.
- Establish encrypted remote connectivity to a private network.
- Enable remote desktop access through the VPN.
- Understand network routing, port forwarding, and connectivity troubleshooting.
- Document security considerations and potential improvements.

## Technologies Used

 | Category | Technology |
 | --- | --- |
 | Hardware | Raspberry Pi 5 |
 | Operating System | Raspberry Pi OS Lite (64-bit) |
 | VPN Management | PiVPN |
 | VPN Protocol | WireGuard |
 | Remote Desktop | RustDesk |
 | Client/Target OS | Windows 11 |
 | Networking | Ethernet, UDP, IP routing, port forwarding |
 | Networking tools | SSH, Ping |

## Network Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/Network_diagram_dark.drawio.png">
  <source media="(prefers-color-scheme: light)" srcset="diagrams/Network_diagram_light.drawio.png">
  <img alt="Architecture Diagram" src="diagrams/Network_diagram_light.drawio.png">
</picture>


## Implementation

### 1. Preparing Raspberry Pi OS  
#### 1.1 Flashing the Operating System  
1. Insert the microSD card into the computer.
2. Download, install, and open [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
3. Configure the following settings:

 | Setting | Configuration |
 | --- | --- |
 | Device | Raspberry Pi 5 |
 | Operating System | Raspberry Pi OS Lite (64-bit) |
 | Storage | microSD card |
 | Hostname | pi-vpn |  
#### 1.2 Initial System Configuration  
During the Raspberry Pi Imager customization process, I configured the following settings:  
 - Username and password: Configured a local account for administration.
 - SSH: Enabled SSH for remote command-line administration.
 - Wireless networking: Configured if required. This was not necessary for my initial wired connection.
 - Raspberry Pi connect: Enabled as an additional remote-management option.
#### 1.3 Initial Boot and Network Configuration
After writing the operating system to the microSD card, I inserted it into the Raspberry Pi and powered on the device. 

I then configured DHCP reservation on the router to ensure the Raspberry Pi consistently received the same local IP address.  

<details>
<summary><b>Troubleshooting Note: SSH Connection Timed Out</b></summary>
<br>

* **Issue:** Unable to SSH into the Raspberry Pi from the desktop due to the devices being on separate network paths/subnets.
* **Resolution:** Connected both the desktop and the Raspberry Pi to the same Ethernet switch, placing them on the same local wired network for direct communication.
</details>  

### 2. Installing and configuring PiVPN  
#### 2.1 Installing PiVPN  
After establishing SSH access to the Raspberry Pi (username@hostname.local or through Raspberry Pi connect), I initiated the PiVPN installation using the official installation script.  
```bash
curl -L https://install.pivpn.io | bash
```
This command retrieves the PiVPN installation script and passes its contents directly to the Bash interpreter for execution.  
  
You will be presented with the following screen.
<img width="1081" height="571" alt="image" src="https://github.com/user-attachments/assets/cd13e8ff-c204-4345-afb0-29c571953442" />  

#### 2.2 PiVPN Configuration  
During the PiVPN installation process, I configured the following options:  

 | Configuration | Selection |
 | --- | --- |
 | Network Interface | eth0 |
 | IP Configuration | Reserved Local IP | 
 | VPN software | WireGuard |
 | WireGuard port | 51820/UDP |
 | DNS provider | Google |  
 | Public IP or DNS | Public IP | 
 | Updates | Unattended upgrades enabled | 

  #### Configuration Decisions  
  - Network interface: Selected eth0 to use the Raspberry Pi's wired network connection.  
  - VPN protocol: Selected WireGuard for its modern cryptographic design, relatively lightweight implementation, and performance characteristics.  
  - VPN port: Configured WireGuard to listen on UDP port 51820.  
  - DNS provider: Selected Google DNS for DNS resolution by VPN clients.  
  - Unattended upgrades: Enabled automatic updates to help maintain the system's security and patch status.  
  
After completing the installation, I rebooted the Raspberry Pi when prompted.  

### 3. Generating and Configuring VPN Client Profiles.
In order for a client device to connect to the VPN server, it must have a WireGuard client configuration profile. PiVPN provides a built-in utility to generate these profiles for individual client devices.  

#### 3.1 Generate a Client Configuration Profile
1. On the Raspberry Pi VPN server, execute the following command to generate a new client profile:  
```bash
pivpn add
```
2. When prompted, enter a name for the client profile. This name will be used to identify the individual device within the PiVPN server configuration.  
3. Once the profile has been generated, PiVPN will create a WireGuard configuration file containing the settings required for the client device to establish a VPN connection.
<img width="891" height="340" alt="image" src="https://github.com/user-attachments/assets/3644c92c-b8af-4bc7-bfa5-6ef8b9961a96" />


#### 3.2 Transfer the Client Configuration  
After generating the client profile, I transferred the configuration file to my local machine.  

Because the WireGuard configuration contains sensitive cryptographic credentials, I used SCP (Secure Copy Protocol) to transfer the file over an SSH connection.  
  
 - Security Consideration: The WireGuard configuration file contains cryptographic credentials, including the client's private key. Treat this file as sensitive information and avoid sharing it through unsecured channels or storing it in publicly accessible locations.  

<img width="1182" height="75" alt="image" src="https://github.com/user-attachments/assets/49f6d324-41af-4c68-b6b5-727bbdf190ee" />  

#### 3.3 Import the Configuration File into WireGuard  
1. Install and open the WireGuard application on the client device.  
2. Select the option to import a tunnel from a file.  
3. Locate and select the previously transferred WireGuard configuration file.  
4. Once imported, the VPN tunnel will appear within the WireGuard application and can be enabled when needed.  

  
### 4. Configuring Router Port Forwarding  
To allow remote client devices to reach the WireGuard VPN server from outside the home network, I configured a port-forwarding rule on my router.  

Port forwarding directs incoming traffic on a designated port to the Raspberry Pi VPN server on the local network. This allows external WireGuard clients to initiate a connection to the VPN server without exposing unrelated services on the network.  

1. Access the router's administrative interface.  
2. Navigate to the port-forwarding configuration settings.  
3. Create a port-forwarding rule for the WireGuard VPN server, directing incoming UDP traffic on port 51820 to the Raspberry Pi's local IP address.  
4. Save and apply the configuration.  

#### Port-Forwarding Configuration  
  
 | Setting | Value |
 | --- | --- |
 | Service | WireGuard |
 | Protocol | UDP |
 | External Port | 51820 |
 | Internal Port | 51820 |
 | Destination IP | Raspberry Pi's local IP address |
 
 - Security Consideration: Port forwarding exposes the designated service to incoming traffic from the internet. The forwarding rule was limited to the WireGuard service rather than exposing administrative services such as SSH or Remote Desktop directly to the internet.

### 5. Establishing a Remote VPN connection.  
After configuring port forwarding and generating the client configuration file, you need to test the WireGuard connection by being on a different network. In this case, I disconnected from the Wi-Fi and connected to my phone's hotspot so I can verify that the WireGuard tunnel could be established outside the local network.  

#### 5.1 Connecting from an External Network  
1. Disconnect the client laptop from the home Wi-Fi network.  
2. Connect the laptop to an external network, such as a mobile hotspot.  
3. Open the WireGuard application on the client device.  
4. Select the previously imported VPN tunnel.  
5. Activate the tunnel to initiate the connection to the PiVPN server.  

#### 5.2 Verifying VPN Connectivity
Once the tunnel has been activated, I tested communication with the Raspberry Pi's VPN interface from the remote client.  

On the Pi run the command shown here to get the IP of the Pi that WireGuard has provided:  

<img width="890" height="46" alt="Screenshot 2026-11-24 175703" src="https://github.com/user-attachments/assets/12cf27b5-f189-402e-87c6-270b5d092e25" />  

While the client machine is connected to VPN tunnel, ping the Pi to confirm the Pi and the Client device is now officially in the same network.  

<img width="620" height="167" alt="image" src="https://github.com/user-attachments/assets/d93ac406-d524-4bcb-bba7-d8549cb4c1ae" />  
  
The client's assigned VPN IP address can also be verified using the following command:  
  
<img width="667" height="51" alt="image" src="https://github.com/user-attachments/assets/3a000cd8-b958-4945-901c-468e5b81783e" />

#### 5.3 Verification Results
 - Connected to the VPN server from an external network
 - Tested communication with the Raspberry Pi through the VPN interface.
  
### 6. Configuring RustDesk for Remote Desktop Access  
After establishing the VPN connection, I configured RustDesk to remotely access my Windows desktop through the VPN.  

RustDesk provides remote desktop functionality, allowing me to interact with the Windows desktop from my remote laptop.  The connection is initiated using the desktop's private network address rather than exposing remote desktop services directly to the public internet.  
#### 6.1 Installing and Configuring RustDesk  
1. Install [RustDesk](https://rustdesk.com/) on both the remote laptop and the Windows desktop.  
2. On the Windows desktop, go to security settings and enable password authentication on the client device and set your desired password.  
  <img width="916" height="562" alt="image" src="https://github.com/user-attachments/assets/bc388bc4-0b98-4cc6-a5b4-0ba2e30d7f2c" />
  
4. On the remote Laptop, enter the Windows Desktop's private network IP address in RustDesk.    
  <img width="472" height="247" alt="image" src="https://github.com/user-attachments/assets/7dc8dc98-5171-4a24-9a22-d1cd4099c9f0" />
  
5. Initiate the remote connection and verify that the desktop is accessible.  
  
#### 6.2 Testing Remote Desktop Access  
After connecting the remote laptop to the VPN, I initiated a RustDesk session using the Windows desktop's private IP address.   

## Project Outcome  
Successfully established remote desktop access to the Windows desktop through the WireGuard VPN connection. This allows remote administration of my home environment without directly exposing remote desktop services to the public internet.  

## Testing and Validation
The following tests were performed to validate the VPN deployment and remote access functionality.  


 | Test | Purpose | Result |
 | --- | --- | --- |
 | VPN connection from an external network | Verify that the VPN can be accessed outside the home network | Successful |
 | VPN connectivity test | Verify communication between the remote client and VPN server | Successful |
 | Remote desktop access | Verify remote access to the Windows desktop through the VPN | Successful |  

- Verified successful WireGuard connectivity.
- Verified remote access to the home network.
- Successfully accessed the Windows desktop through RustDesk.

Additional firewall and security validation will be documented as the project progresses.

## Security Considerations

- Encrypted VPN communication: WireGuard provides an encrypted tunnel between authorized VPN peers.
- Limited port exposure: Only the WireGuard service is exposed through the router's port-forwarding configuration.
- Remote desktop isolation: Remote desktop access is performed through the VPN rather than directly exposing remote desktop services to the public internet.
- Client authentication: WireGuard uses public-key cryptography to authenticate authorized peers.
- Credential protection: Client configuration files contain sensitive cryptographic credentials and should be stored securely.
- System updates: Unattended upgrades were enabled to help maintain the Raspberry Pi's security patch status.

## Security Limitations
 - The VPN does not protect a compromised client or server.
 - VPN connectivity alone does not provide network segmentation or restrict access to every device on the home network.
 - Port forwarding makes the WireGuard service reachable from the internet, so the server must be maintained and monitored.
 - Additional firewall restrictions and network segmentation may be required to enforce least-privilege access.

## Future Improvements

- Review and harden firewall rules.
- Implement least-privilege network access for VPN clients.
- Document VPN client revocation and key-management procedures.
- Integrate pfSense to introduce network segmentation and isolated lab environments.
- Expand the environment with isolated VirtualBox cybersecurity lab machines.
