# labcore

Bridge between the 

- DHCP
- Dynamic DNS
- NAT/Routing

Stretch Goal

- Dockerize as much as possible

## Implementation

Updates (obviously)

```bash
sudo apt update
sudo apt upgrade
```

We're going to be using dnsmasq for dhcp and dns.

**Install dnsmasq**

```bash
sudo apt install dnsmasq
```

**Configure dnsmasq**

```bash
sudo nano /etc/dnsmasq.conf
```