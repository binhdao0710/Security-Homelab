# Suricata IDS Configuration

## Purpose

I use Suricata to monitor network traffic for suspicious activity.

In my setup, Suricata exclusively monitors traffic from VPN clients.

This help reduces noise from local devices and improves performance on the Raspberry Pi.

---

## Log Configuration

Suricata outputs logs in eve.json format.

These logs include:

- Alerts
- Protocol metadata
- Connection details

---

## Rule Sets

I use the default Suricata rule set provided during installation.

I did not heavily customize rules because my main goal was to understand detection workflows.

---

## Integration with Logging Pipeline

Logs are forwarded using Filebeat to my SIEM server for indexing and visualization.



