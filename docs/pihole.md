# Pi-hole DNS Setup

I run Pi-hole on the Raspberry Pi to provide DNS filtering for both my local network and VPN clients.

Its main purpose in my lab is to block ads and trackers

---

## Basic Configuration

Pi-hole runs on:

- Host: Raspberry Pi
- IP: 192.168.1.58
- Web interface: port 80

I configured my WireGuard VPN clients to use Pi-hole as their primary DNS server.

---

## Blocklists

I use a combination of default and additional blocklists.

### Default Lists
These came with the Pi-hole installation.

### Additional Lists I Added
Currently I have only added the StevenBlack DNS lists, which is a well-maintained archive of malicious domains

---

## Why I Route VPN DNS Through Pi-hole

One of my main goals was to ensure that when I connect remotely, I still get the same DNS protection as if I were at home.

This prevents:

- Accidental connections to malicious domains
- Tracking when browsing remotely
- Exposure to ad networks


