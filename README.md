# office-network-packet-tracer
Office network design using VLSM on 192.168.20.0/23, with a Cisco Packet Tracer topology of one router, two switches and two PCs, configured through the CLI and tested with ping.
                 [ Router ]
          G0/0  /            \  G0/1
  192.168.20.1/25          192.168.20.129/26
              /                \
       [ Switch 1 ]        [ Switch 2 ]
       Software             Support
            |                   |
         [ PC1 ]             [ PC2 ]
   192.168.20.2/25      192.168.20.130/26
   GW 192.168.20.1      GW 192.168.20.129
Support: 50 hosts
Host bits: 6, since 2^6 - 2 = 62 usable (5 bits gives only 30)
Prefix: 32 - 6 = /26, mask 255.255.255.192, block size 64
Software uses 192.168.20.0 - 192.168.20.127, so Support starts at .128
Network:   192.168.20.128/26
Gateway:   192.168.20.129 (first usable, on the router)
Usable:    192.168.20.129 - 192.168.20.190
Broadcast: 192.168.20.191
ARP before the first ping
Before the first ping, PC1 checks the subnet mask and sees that PC2 is in a different subnet, so the packet has to go through the gateway. PC1 broadcasts an ARP request asking who has 192.168.20.1, and the router replies with its MAC address. PC1 then sends the echo request to that MAC, with PC2's IP as the destination. The router also uses ARP on the Support side to find PC2's MAC before delivering it, so the first ping can time out.
