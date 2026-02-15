# WireGuard VPN Setup

## Purpose

I use WireGuard to securely access my home network when I am outside.

This is practical as I will not always be able to access my setup, and I wish to have the same ad-free experience and access other services like Suricata

---

## Deployment Method

I installed WireGuard using PiVPN on the Raspberry Pi.

This simplified key management and client configuration.

---

## Setup

My ISP uses CGNAT for IPv4, which prevents inbound connections.

Because of this, I cannot directly expose services over IPv4.

However, I am assigned a publicly routable IPv6 address, which was what I ended up using 

My home network does not have a static public IP address, so I needed a way to consistently reach the VPN server.

I used Duckdns, which allows me to create a free DNS that supports dynamic IPV6, and configured a cron job that updates the IPV6 prefix every 30 minutes.


---

## DNS Configuration

I configured VPN clients to use Pi-hole as their DNS server so that all remote browsing benefits from filtering.

---

## Interface Design Choice

Suricata monitors the wg0 interface.

This ensures that all VPN traffic is inspected after decryption.

---

## Things I Learned

The biggest challenge was understanding how IPv6 addressing works compared to IPv4, especially with ISP restrictions like CGNAT.
