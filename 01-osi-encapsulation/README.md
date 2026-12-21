# Lab 01: OSI vs. TCP/IP Encapsulation & MAC Rewriting

![Topology](topology.png)

## 1. Goal
Verify in real time using Cisco Packet Tracer Simulation Mode that:
- **Layer 3 (IP) addresses** stay the same from sender to receiver.
- **Layer 2 (MAC) addresses** change at every router hop.

## 2. Topology & Addressing
`PC0` — `Switch0 (2960)` — `Router0 (1941)` — `Server0`

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | FastEthernet0 | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| **Router0** | GigabitEthernet0/0 | `192.168.1.1` | `255.255.255.0` | — |
| **Router0** | GigabitEthernet0/1 | `10.0.0.1` | `255.255.255.0` | — |
| **Server0** | FastEthernet0 | `10.0.0.2` | `255.255.255.0` | `10.0.0.1` |

## 3. Router0 Configuration (Cisco IOS)
```text
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.0
no shutdown
exit

end
write memory