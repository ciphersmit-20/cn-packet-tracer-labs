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
```

## 4. What I Observed (Simulation Mode — ICMP)
After running `ping 10.0.0.2` from `PC0` (twice, since the first ping triggers ARP to resolve MAC addresses), I stepped through the packet using **Capture/Forward** and inspected the **PDU Details**:

* **Inbound vs. Outbound PDU:**
  * **Inbound PDU** = the packet *as it arrives* at a device.
  * **Outbound PDU** = the packet *as it leaves* a device after processing.

### Switch0 (Layer 2) — No Header Rewrite
A switch only reads MAC addresses to forward frames; Inbound and Outbound headers stay identical.

**Inbound PDU:**
![Switch0 Inbound PDU](switch-inbound-pdu.png)

**Outbound PDU:**
![Switch0 Outbound PDU](switch-outbound-pdu.png)

### Router0 (Layer 3) — MAC Rewritten, IP Unchanged
A router strips the old Layer 2 header and attaches a new one for the next hop, while keeping the Layer 3 IP header intact.

**Inbound PDU (from PC0):**
* L3 IP: `192.168.1.2` → `10.0.0.2`
* L2 MAC: `PC0` → `Router0 G0/0`

![Router0 Inbound PDU](router-inbound-pdu.png)

**Outbound PDU (toward Server0):**
* L3 IP: `192.168.1.2` → `10.0.0.2` *(unchanged)*
* L2 MAC: `Router0 G0/1` → `Server0` *(rewritten)*

![Router0 Outbound PDU](router-outbound-pdu.png)

## 5. Key Takeaways for Interviews
1. **End-to-end vs. Hop-to-hop:** IP addresses handle end-to-end routing; MAC addresses only handle single-hop delivery across the local link.
2. **First Ping Timeout:** In a fresh network, the first ICMP ping often times out because the sender pauses to run **ARP** and discover the next hop's MAC address.
3. **OSI for Troubleshooting:** Even though the internet runs on TCP/IP, the 7-layer OSI model makes it easy to isolate faults (L1 cables/link lights → L2 MAC/ARP → L3 IP/routing → L4 ports/firewall).