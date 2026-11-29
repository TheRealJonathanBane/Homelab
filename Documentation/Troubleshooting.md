# Troubleshooting Issues I Have Faced
1. Internet keeps dropping intermittently
    * I only connected my Proxmox setup into my ISP Router instead of plugging another line from my OPNsense ethernet port to the other LAN port on the ISP Router. Bought another cable at the store (Layer 1 issue)
2. Cisco Switch was not saving the config
   * Found out that the old switch still had parts of the config of when it was in a switch stack, had to clear the startup-config along with the vlan.dat and performed a write erase. (Layer 1 issue)
3.  VPN was not able to connect
    * The endpoint was misconfigured, I was putting in the original gateway that leads to the ISP Router instead of the Public IP that was associated to it, changed the endpoint to a public IP along with assigning a STATIC NAT and route where it can connect to the public internet on the ISP Router (Layer 3 issue)
4. Unable to perform the Inter-VLAN Routing from the Cisco Switch to OPNsense
   * Had to create an SVI for the Transit VLAN, 192.168.6.2 - VLAN 200. Set the last port (G1/0/48) as the trunk and put in the default route to 192.168.6.1 which was the opnsense interface. (Layer 2/Layer 3)
5. DHCP was not working, did not assign an IP address to my machines.
     * Incorrect helper-address, I listed the helper-address as 192.168.6.2 this Cisco's SVI for VLAN 200, instead it should be 192.168.6.1 where OPNsense has the DHCP server. (Layer 3)
