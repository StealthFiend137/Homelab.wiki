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

1. **Configure network adapters**

   Get the adapter names

   ```bash
   ip a
   ```

   output should look like the following:

   ```
   1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
       link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
       inet 127.0.0.1/8 scope host lo
          valid_lft forever preferred_lft forever
       inet6 ::1/128 scope host noprefixroute
          valid_lft forever preferred_lft forever
   2: enp0s3: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
       link/ether 08:00:27:d9:a0:d5 brd ff:ff:ff:ff:ff:ff
   3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
       link/ether 08:00:27:6c:02:a3 brd ff:ff:ff:ff:ff:ff
       inet 192.168.0.62/24 metric 100 brd 192.168.0.255 scope global dynamic enp0s8
          valid_lft 84507sec preferred_lft 84507sec
       inet6 fe80::a00:27ff:fe6c:2a3/64 scope link
          valid_lft forever preferred_lft forever
   ```

   Make a note of the ethernet adapters that has the external ip address. Our network adapters are using consitent devicce naming so they're in the format `enp?s?`.

   Update the netplan configuration file to give a static ip to adapter connected to the internal network, in this case `enp0s3`.  This is clearly seen by it not already having an IP address.  We're using a default ubuntu 22.04 LTS installation for this so the filename we're modifying is `50-cloud-init.yaml`

   ```bash
   sudo nano /etc/netplan/50-cloud-init.yaml
   ```

   The initial contents should look like this

   ```bash
   network:
       ethernets:
           enp0s8:
               dhcp4: true
       version: 2
   ```

   Modify the file to include a static IP for the `enp0s3` interface.  We'll be setting the static IP address of this server to `172.16.20.1`, and later configuration will point DNS and Gateway here.

   ```bash
   network:
       ethernets:
           enp0s8:
               dhcp4: true
           enp0s3:
               dhcp4: false
               addresses: [172.16.20.1/16]
       version: 2
   ```

   Save the file, then apply and check that it's worked.

   ```bash
   sudo netplan apply
   ip a
   ```

   Confirm that the adapter is now using the configured static IP in the output

   ```bash
   ~$ sudo netplan apply
   ~$ ip a
   1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
       link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
       inet 127.0.0.1/8 scope host lo
          valid_lft forever preferred_lft forever
       inet6 ::1/128 scope host noprefixroute
          valid_lft forever preferred_lft forever
   2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
       link/ether 08:00:27:d9:a0:d5 brd ff:ff:ff:ff:ff:ff
       inet 172.16.20.1/16 brd 172.16.255.255 scope global enp0s3
          valid_lft forever preferred_lft forever
       inet6 fe80::a00:27ff:fed9:a0d5/64 scope link
          valid_lft forever preferred_lft forever
   3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
       link/ether 08:00:27:6c:02:a3 brd ff:ff:ff:ff:ff:ff
       inet 192.168.0.62/24 metric 100 brd 192.168.0.255 scope global dynamic enp0s8
          valid_lft 86398sec preferred_lft 86398sec
       inet6 fe80::a00:27ff:fe6c:2a3/64 scope link
          valid_lft forever preferred_lft forever
   ```

1. **Configure `dnsmasq`**

   We're going to be using dnsmasq for dhcp and dns.
  
   1. Install `dnsmasq`

      ```bash
      sudo apt install dnsmasq
      ```

   1. Configure `dnsmasq`

      ```bash
      sudo nano /etc/dnsmasq.conf
      ```

      The entirity of the file will be comented out.  Add the following to the file and save.

      ```bash
      interface=enp0s3
      dhcp-range=172.16.20.50, 172.16.20.200
      dhcp-option=3,172.16.20.1
      dhcp-option=6,172.16.20.1

      domain=lab.arpa
      address=/lab.arpa/172.16.20.1
      ```

      Stop and disable systemd-resolved as that interferres with the dhcp server within dnsmasq, restart the dnsmasq service to apply these changes

      ```bash
      sudo systemctl stop systemd-resolved
      sudo systemctl disable systemd-resolved
      sudo /etc/init.d/dnsmasq restart
      ```