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
