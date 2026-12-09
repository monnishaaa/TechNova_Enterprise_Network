# TechNova Enterprise Network Design and Configuration

## Project Overview

TechNova Enterprise Network is a simulated enterprise network designed and configured using Cisco Packet Tracer.

The project represents a fictional company, TechNova Solutions, with three departments: HR, IT, and Finance. Each department operates on a separate IP network, connected through a central router to enable communication between departments.

The network implements DHCP for automatic IP address allocation, DNS for internal domain name resolution, and HTTP for hosting a company webpage.

This project demonstrates practical knowledge of enterprise network design, device configuration, network services, connectivity testing, and basic troubleshooting.

## Project Objectives

- Design an enterprise network using Cisco Packet Tracer.
- Configure router interfaces for three departments.
- Implement DHCP for automatic IP address assignment.
- Configure DNS for internal domain name resolution.
- Set up an HTTP server to host a company webpage.
- Establish communication between departmental networks.
- Perform network connectivity testing and verification.

## Technologies and Tools Used

| Technology / Tool | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| Cisco 2911 Router | Interdepartmental routing |
| Cisco 2960 Switches | Departmental connectivity |
| IPv4 Addressing | Network addressing |
| DHCP | Automatic IP allocation |
| DNS | Domain name resolution |
| HTTP | Webpage hosting |
| ICMP | Connectivity testing |

## Network Architecture

The simulated enterprise network consists of three departments connected through a central router.

### Departmental Network Details

| Department | Number of PCs | Network Address | Default Gateway |
|---|---:|---|---|
| HR | 5 | 192.168.10.0/24 | 192.168.10.1 |
| IT | 5 | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 5 | 192.168.30.0/24 | 192.168.30.1 |

### Network Devices

- 1 Cisco 2911 Router
- 3 Cisco 2960 Switches
- 15 PCs
- 1 Server

### Network Topology

<img width="940" height="587" alt="image" src="https://github.com/user-attachments/assets/43be1c61-f593-474c-b4bb-e521269d4e61" />


## Network Configuration

### 1. Router Configuration

A Cisco 2911 router was configured with three Gigabit Ethernet interfaces, one for each department.

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/2
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

end
```

**Verification Command**

```bash
show ip interface brief
```

All three router interfaces were verified as operational (`up/up`).

<img width="940" height="495" alt="image" src="https://github.com/user-attachments/assets/57a09e65-ea12-490d-afb7-d73e611a7375" />


### 2. IP Addressing Scheme

The network uses IPv4 addressing with a `/24` subnet mask (`255.255.255.0`).

| Device | IP Address |
|---|---|
| HR Gateway | 192.168.10.1 |
| IT Gateway | 192.168.20.1 |
| Finance Gateway | 192.168.30.1 |
| Server | 192.168.20.100 |
| HR PCs | 192.168.10.21 – 192.168.10.25 |
| IT PCs | 192.168.20.21 – 192.168.20.25 |
| Finance PCs | 192.168.30.21 – 192.168.30.25 |

The server uses a static IP address, while the PCs receive their IP addresses dynamically through DHCP.

### 3. Routing Configuration

The router automatically identifies directly connected networks through its configured interfaces.

**Verification Command**

```bash
show ip route
```

The routing table was checked to verify the three directly connected departmental networks.

<img width="940" height="497" alt="image" src="https://github.com/user-attachments/assets/e8e2caad-6d51-448c-b16a-3da39912b9ab" />


### 4. DHCP Configuration

Dynamic Host Configuration Protocol (DHCP) was configured on the router to automatically assign IP addresses to all 15 PCs.

Three DHCP pools were created:

- HR_POOL
- IT_POOL
- FINANCE_POOL

**DHCP Address Exclusion**

The first 20 addresses in each departmental subnet were reserved for gateways and other static network devices. The server IP address was also reserved separately.

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp excluded-address 192.168.20.100
```

**Example: HR DHCP Pool Configuration**

```bash
ip dhcp pool HR_POOL
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.100
```

The IT and Finance DHCP pools were configured with their respective network addresses and default gateways.

**DHCP Verification Commands**

```bash
show ip dhcp pool
show ip dhcp binding
```

All 15 PCs successfully received IP addresses through DHCP, with five devices in each department.

<img width="940" height="495" alt="image" src="https://github.com/user-attachments/assets/20a73a1b-5f66-4b23-b4b4-699a01e5eba9" />


### 5. DNS Configuration

Domain Name System (DNS) was configured on the server to resolve an internal domain name to its corresponding IP address.

| DNS Setting | Value |
|---|---|
| Domain Name | `www.technova.com` |
| Record Type | A Record |
| IP Address | 192.168.20.100 |

The DNS service was enabled on the server.

**Note:** `www.technova.com` is an internal domain name used exclusively within the Cisco Packet Tracer simulation. It is not a publicly hosted project website.

**DNS Testing Command**

```bash
ping www.technova.com
```

The domain name successfully resolved to `192.168.20.100`, and the server responded to the ping requests.

<img width="940" height="498" alt="image" src="https://github.com/user-attachments/assets/39c35057-5ee8-4c79-b4ed-f0ce9972e3bf" />


### 6. HTTP Server Configuration

An HTTP service was enabled on the server to host a simple company webpage.

The webpage contains:

- Welcome to TechNova Solutions
- Enterprise Network
- Company network portal
- HR, IT, and Finance departments

The webpage was accessed through the internal simulated address:

`http://www.technova.com`

The webpage was successfully displayed using the Packet Tracer PC web browser.

<img width="940" height="496" alt="image" src="https://github.com/user-attachments/assets/e87963ef-6438-4300-bf34-983b5c630121" />


## Network Testing and Verification

Connectivity between the three departments was tested using the `ping` command.

| Source Department | Destination Department | Result |
|---|---|---|
| HR | IT | Successful |
| HR | Finance | Successful |
| IT | Finance | Successful |

All three interdepartmental connectivity tests were successful.

## Project Results

The project successfully demonstrates:

- Enterprise network topology design.
- Router interface configuration.
- Communication between three departmental networks.
- Automatic IP address allocation using DHCP.
- DNS-based internal domain name resolution.
- HTTP webpage hosting.
- Interdepartmental connectivity testing.

## Learning Outcomes

Through this project, I gained practical experience in:

- Understanding enterprise network architecture.
- Configuring router interfaces and default gateways.
- Working with IPv4 addressing and subnet masks.
- Implementing DHCP services.
- Understanding DNS and HTTP services.
- Verifying network connectivity using ICMP.
- Using Cisco Packet Tracer for network simulation and troubleshooting.

## Future Enhancements

- Implement VLANs for departmental network segmentation.
- Configure Access Control Lists (ACLs) to control network traffic.
- Implement inter-VLAN routing.
- Introduce firewall and network security configurations.
- Add network monitoring and troubleshooting features.

## Project Structure

```text
TechNova-Enterprise-Network/
│
├── TechNova_Enterprise_Network.pkt
├── Project_Report.pdf
│
├── Configuration/
│   └── router-configuration.txt
│
├── Screenshots/
│   ├── 01-Network-Topology.png
│   ├── 02-Router-Interfaces.png
│   ├── 03-Routing-Table.png
│   ├── 04-DHCP-Pools.png
│   ├── 05-DHCP-Bindings.png
│   ├── 06-Interdepartment-Ping.png
│   ├── 07-DNS-Test.png
│   └── 08-TechNova-Website.png
│
└── README.md
```
- [Router Configuration](Configuration/router-configuration.txt)

## Project Screenshots

### 1. Network Topology
![Network Topology](Screenshots/01-Network-Topology.png)

### 2. Router Interface Configuration
![Router Interfaces](Screenshots/02-Router-Interfaces.png)

### 3. Routing Table
![Routing Table](Screenshots/03-Routing-Table.png)

### 4. DHCP Configuration
![DHCP Pools](Screenshots/04-DHCP-Pools.png)

### 5. DHCP IP Address Allocation
![DHCP Bindings](Screenshots/05-DHCP-Bindings.png)

### 6. Interdepartment Connectivity
![Interdepartment Ping](Screenshots/06-Interdepartment-Ping.png)

### 7. DNS Resolution
![DNS Test](Screenshots/07-DNS-Test.png)

### 8. Web Server
![TechNova Website](Screenshots/08-TechNova-Website.png)

## Disclaimer and Copyright

This project was independently developed for educational and learning purposes using Cisco Packet Tracer.

Cisco and Packet Tracer are trademarks or registered trademarks of Cisco and/or its affiliates. This project is not affiliated with, endorsed by, or sponsored by Cisco.

TechNova Solutions is a fictional company name created for this networking project. The domain name `www.technova.com` is used only as an internal DNS entry within the network simulation.

All original project documentation, configurations, and screenshots included in this repository are provided for educational demonstration.

## Author

**Monisha Pavendan**

Electronics and Communication Engineering (ECE)

**Project:** TechNova Enterprise Network Design and Configuration
