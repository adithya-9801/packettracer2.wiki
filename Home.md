## Requirements for the network simulation.

_Connections:_

_3 routers_

_3 switches_

_2 end devices per network_

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/0b32aca1-dea7-4dfd-942b-73a442e04b52)


1. Use RIP protocol to enable communications between all the systems:

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/fd5d4794-99cb-4882-8fc8-ff853e04a2f2)

After Configuring the Dynamic Routing using RIP Protocol in each router with the above-specified network address, we will able to send packets from any device and from any network.

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/4fbc1707-7a1b-48a5-aebc-e35d28b37867)

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/256de9b0-a468-45b5-9acc-b30489f49534)


2. Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individualhost(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A).

**_To write the ACL for the above question, Open Router0 CLI and type thefollowing command:_**

enable configure terminal access-list 105 deny ip 192.168.1.0 0.0.0.255 host 192.168.2.11 access-list 105 permitip any any interface se0/1/0 ip access-group 105 out

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/8fe8761a-b078-4701-ba13-3f473f929ef9)


3. Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/e9271b59-3021-41d7-905d-b4ca09afb8cb)

_After Configuring the above telnet configuration in the Router0, All systems is able to connect telnet of theRouter0_

192.168.3.0 Network Connecting Telent to Router0(192.168.1.1):

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/a3d12fc4-23da-45a3-b62d-d2e38d986b49)



192.168.2.0 Network Connecting Telent to Router0(192.168.1.1):

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/a4b4d7f5-db9e-439d-a74e-c7edd76acfed)


4. Create an ACL rule to block any one network from accessing only thetelnet protocol of that router. But all other devices from other networksshould be able to take telnet after this rule.

We are writing ACL to block 192.168.3.0 Network from accessing only the telnet protocol.

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/9159c896-0f66-4e52-8d0c-eca5375c7286)

_Telnet Connection in Network 192.168.1.0_

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/ff0fec64-373b-47b7-94c7-4342549236e0)

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/ceffbd9b-d016-4d61-a58e-c56854bf6851)

![image](https://github.com/adithya-9801/packettracer2/assets/103358857/b358ee69-7a28-47ec-9e8b-fee4a66a308b)


