# GNS3 OpenWrt Two-LAN Routing Project

## Requirements

- GNS3
- GNS3 VM
- OpenWrt appliance: https://gns3.com/marketplace/appliances/openwrt-2

## Topology

![GNS3 OpenWrt topology](topology.png)

```text
PC1 --- Switch1 --- OpenWrt --- Switch2 --- PC2
```

## Addressing Plan

| Device | Interface | IP address | Default gateway |
|---|---|---|---|
| OpenWrt | eth0 | 192.168.1.1/24 | — |
| OpenWrt | eth1 | 192.168.2.1/24 | — |
| PC1 | e0 | 192.168.1.10/24 | 192.168.1.1 |
| PC2 | e0 | 192.168.2.10/24 | 192.168.2.1 |

## Final Configuration Summary

### OpenWrt

```bash
uci set network.lan=interface
uci set network.lan.device='eth0'
uci set network.lan.proto='static'
uci set network.lan.ipaddr='192.168.1.1'
uci set network.lan.netmask='255.255.255.0'

uci -q delete network.wan
uci -q delete network.wan6

uci set network.lan2=interface
uci set network.lan2.device='eth1'
uci set network.lan2.proto='static'
uci set network.lan2.ipaddr='192.168.2.1'
uci set network.lan2.netmask='255.255.255.0'

uci commit network
/etc/init.d/network restart

sysctl -w net.ipv4.ip_forward=1

/etc/init.d/firewall stop
/etc/init.d/firewall disable
```

### PC1

```bash
ip 192.168.1.10/24 192.168.1.1
save
```

### PC2

```bash
ip 192.168.2.10/24 192.168.2.1
save
```

### Connectivity Test

From PC1:

```bash
ping 192.168.2.10
```

From PC2:

```bash
ping 192.168.1.10
```
