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

**Get prerequisite information for configuring dnsmasq**

Get the ethernet names as we'll need these in the `dnsmasq.conf` file

```bash
ip a
```

example output

```bash
$ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 07:00:f7:d9:a0:d5 brd ff:ff:ff:ff:ff:ff
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 07:00:f7:d9:a0:d6 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.62/24 metric 100 brd 192.168.0.255 scope global dynamic enp0s8
       valid_lft 86006sec preferred_lft 86006sec
    inet6 fe80::a00:27ff:fe6c:2a3/64 scope link
       valid_lft forever preferred_lft forever
```



```bash
$sudo nano /etc/dnsmasq.conf
```