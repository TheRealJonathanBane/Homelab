# These are Firewall Rules

Interfaces being used on OPnsense:
Transit_VLAN
WAN
WG (Wireguard VPN)

Network: ALL Addresses in that Interface
Address: One Address in that Interface

Alias:
PrivateNetworks: 172.16.0.0/12, 10.0.0.0/8, 192.168.0.0/16

Transit_VLAN Firewall Rules:
(PASS) Source Transit_VLAN Network -> Transit_VLAN address port 53 (Domain TCP/UDP) common rule to Allow access to the DNS
(PASS) Source Transit_VLAN Network -> !PrivateNetworks any port (TCP) Block access to private networks and allow access to the internet

WAN Firewall Rules:
(PASS) Source WAN Network -> 192.168.1.1/32 (Gateway) port 53 (Domain TCP/UDP) common rule to Allow access to the DNS
(PASS) Source WAN Network -> (Not Private Networks) !PrivateNetworks any port (TCP) Block access to private networks and allow access to the internet
(PASS) Source any ->  51820 (UDP) Opens up Wireguard Port

WG Firewall Rules:
(PASS) Source WG Network -> 192.168.1.1/32 (Gateway) port 53 (Domain TCP/UDP) common rule to Allow access to the DNS
(PASS) Source WG Network -> (Not Private Networks) !PrivateNetworks any port (TCP) Block access to private networks and allow access to the internet
(PASS) Source any ->  51820 (UDP) Opens up Wireguard Port
