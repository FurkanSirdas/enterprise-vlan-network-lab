# Enterprise VLAN Network Lab

Enterprise-level VLAN infrastructure project built with Cisco Packet Tracer.

This project simulates a small enterprise network environment with VLAN segmentation, inter-VLAN routing, DHCP services, SSH secure management, centralized Syslog monitoring, and an internal company web server.

---

# VLAN Configuration

## VLAN Creation

```bash
vlan 10
name HR

vlan 20
name IT

vlan 30
name FINANCE

vlan 40
name SERVER
```

---

# Router-on-a-Stick Configuration

```bash
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0

interface gigabitEthernet 0/0.40
encapsulation dot1Q 40
ip address 192.168.40.1 255.255.255.0
```

---

# DHCP Configuration

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.9
ip dhcp excluded-address 192.168.20.1 192.168.20.9
ip dhcp excluded-address 192.168.30.1 192.168.30.9

ip dhcp pool HR
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 8.8.8.8

ip dhcp pool IT
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 8.8.8.8

ip dhcp pool FINANCE
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 8.8.8.8
```

---

# SSH Secure Remote Access

```bash
hostname Router0
ip domain-name atlas.local
username admin secret cisco123

crypto key generate rsa
ip ssh version 2

line vty 0 4
login local
transport input ssh
```

---

# Console & Enable Security

```bash
enable secret atlas123

line console 0
password cisco
login

service password-encryption
```

---

# Syslog Monitoring Configuration

```bash
logging 192.168.40.10
service timestamps log datetime msec
```

---

# Internal Web Server

Internal company web portal hosted on the server VLAN.

```text
http://192.168.40.10
```

---

# VLAN Structure

| VLAN | Department | Network |
|------|-------------|---------|
| 10 | HR | 192.168.10.0/24 |
| 20 | IT | 192.168.20.0/24 |
| 30 | FINANCE | 192.168.30.0/24 |
| 40 | SERVER | 192.168.40.0/24 |

---

# Features

- VLAN segmentation
- Inter-VLAN routing
- DHCP automatic IP assignment
- SSH secure remote management
- Syslog centralized monitoring
- Internal web server
- Multi-switch enterprise topology
- Department-based network architecture

---

# Technologies Used

- Cisco Packet Tracer
- VLAN
- Router-on-a-Stick
- DHCP
- SSH
- Syslog
- HTTP Server

---

# Author

Furkan Sırdaş
