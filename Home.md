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

set up static ip address on the local adapter
```bash

```

We're going to be using dnsmasq for dhcp and dns.

1. **Installing and configuring `dnsmasq`**

   1. Install `dnsmasq`

      ```bash
      sudo apt install dnsmasq
      ```

   1. Configure `dnsmasq`

      ```bash
      $sudo nano /etc/dnsmasq.conf
      ```