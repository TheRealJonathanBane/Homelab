# This is how to configure Wireguard

1. Install the Wireguard Add-On
2. Create an Instance (Example: Name: Bane, Listen Port: 51820, Tunnel Address: 10.11.11.1/24)
3. Go to the Peer Generator
4. Download Wireguard App on Phone
5. Put in Peer Information: (Example: Endpoint: Public IP Address, Allowed IPs: Whichever, DNS Server: The internal network's Gateway in this case 192.168.1.1) and scan the QR Code.
6. Insert the Firewall rules to allow 51820 Port
7. Go into the main ISP Router and allow the address and port with port forwarding pointing to OPNsense.
8. Test it out and you should be able to connect to all devices within the network.
