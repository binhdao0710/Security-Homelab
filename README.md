# Home Security Monitoring Lab 

<img width="923" height="514" alt="Screenshot 2026-02-15 111106" src="https://github.com/user-attachments/assets/b7e77d27-3456-4497-8b73-e9793f45c545" />

## Project Overview

This project is a self-hosted cybersecurity homelab designed to simulate an enterprise-style remote access monitoring environment.

The lab integrates secure VPN access, DNS threat filtering, network intrusion detection, centralized log collection, and SIEM visualization.

The goal of this project is to allow me to experiment with different network technologies and learn hands-on skills such as:

- Network security architecture
- Intrusion detection deployment
- Secure remote access design
- Log aggregation pipelines
- SIEM implementation and monitoring

---

## Architecture Summary

The homelab consists of two primary systems:

### Raspberry Pi — Security Gateway Node
IP Address: **192.168.1.58**

This device functions as the central network security and services node, hosting:

- WireGuard VPN gateway
- Pi-hole DNS filtering
- Suricata intrusion detection system
- OpenMediaVault NAS
- Filebeat log forwarding

---

### Ubuntu Server — SIEM Monitoring Node
IP Address: **192.168.1.39**

This system acts as the centralized monitoring platform, visualizing event logs and alerts from the Suricata instance, running:

- Elasticsearch (port 9200)
- Kibana

---

## Network Architecture

The lab operates within a private LAN subnet (192.168.1.0/24) behind a home router.

Secure remote access is provided through WireGuard VPN hosted on the Raspberry Pi.

The VPN endpoint is exposed using dynamic IPv6 DNS via DuckDNS, allowing connectivity without a static public IP.

---

## Security Components

### WireGuard VPN
Provides encrypted remote access to the network and acts as the primary external entry point.

---

### Pi-hole DNS Filtering
The Pi-hole instance is configured to provide a better web browsing experience and DNS-level security protection by:

- Blocking malicious domains
- Preventing tracking and advertisements
- Filtering DNS traffic for VPN users

Dashboard accessible on port **80**.

---

### Suricata Intrusion Detection System

Suricata is configured to monitor the **WireGuard interface (wg0)** to inspect remote-access traffic.

This decision is made to: 

- Reduce noise from internal LAN traffic
- Focuse detection on external threats via VPN connection
- Improve system performance on Raspberry Pi hardware

---

### OpenMediaVault NAS

Provides centralized network storage services.

Dashboard accessible on port **8080**.

---

## SIEM Log Pipeline

The lab implements a centralized logging architecture.

### Log Flow

Suricata Alerts → eve.json
→
Filebeat (Raspberry Pi)
→
Elasticsearch (Ubuntu Server)
→
Kibana Dashboards

---

## Future Implementations

In the future, I plan to overcome the limitations of the ISP-provided router by placing it into bridge mode and deploying a pfSense instance as the primary gateway.

This would provide finer control over network routing, firewall rules, and monitoring, while avoiding some of the reliability and firmware limitations of the default ISP device.
